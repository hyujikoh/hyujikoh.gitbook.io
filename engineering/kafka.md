---
tags:
  - kafka
  - event-driven
---

# Kafka 이벤트 파이프라인 구축: 로컬 이벤트에서 글로벌로

## 이 글을 작성하게 된 이유 <a href="#undefined" id="undefined"></a>

지난주에는 스프링 로컬 이벤트로 주문 생성 메서드의 관심사를 분리해 봤습니다.\
결제 이후 각 도메인의 행위(재고 차감, 쿠폰 사용, 행동 추적)를 이벤트로 분리하고 나니\
응용 메서드가 한결 가벼워졌고, 각 도메인이 자기 관심사만 보는 구조가 자연스럽게 나왔습니다.

`PaymentEntity`에서 직접 `PaymentCompletedEvent`를 발행하고,\
`OrderEventHandler`와 `DataPlatformEventHandler`에서 각각 관심 있는 부분만 처리하도록 했습니다.

{% tabs %}
{% tab title="PaymentEntity" %}
```java
public class PaymentEntity extends BaseEntity {
        /**
     * 결제 완료 처리 (도메인 이벤트 발행)
     */
    public void completeWithEvent() {
        complete();

        // 도메인 이벤트 발행 (이벤트 핸들러에서 데이터 플랫폼 연동 처리)
        registerEvent(new PaymentCompletedEvent(
                this.transactionKey,
                this.orderNumber,
                this.userId,
                this.amount,
                this.cardType
        ));
    }


    /**
     * 결제 실패 처리 (도메인 이벤트 발행)
     */
    public void fail(String reason) {

        if (this.paymentStatus != PaymentStatus.PENDING) {
            throw new IllegalStateException(
                    String.format("PENDING 상태의 결제만 실패 처리할 수 있습니다. (현재 상태: %s)", this.paymentStatus)
            );
        }
        this.failureReason = reason;
        this.paymentStatus = PaymentStatus.FAILED;

        // 도메인 이벤트 발행 (이벤트 핸들러에서 데이터 플랫폼 연동 처리)
        registerEvent(new PaymentFailedEvent(
                this.transactionKey,
                this.orderNumber,
                this.userId,
                this.amount,
                this.cardType,
                reason
        ));
    }
    
}
```
{% endtab %}

{% tab title="OrderEventHandler" %}
```java
// 주문에 대한 이벤트 핸들러
@Component
@Slf4j
@RequiredArgsConstructor
public class OrderEventHandler {
@Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handlePaymentCompleted(PaymentCompletedEvent event) {
        Long orderId = event.orderNumber();
        Long userId = event.userId();

        // 1. 주문 확정 처리
        executeSafely("PAYMENT_COMPLETED", orderId, userId,
                () -> orderFacade.confirmOrderByPayment(orderId, userId));

        // 2. Kafka 이벤트용 Outbox 저장
        try {
            savePaymentSuccessToOutbox(event);
        } catch (Exception e) {
            log.error("결제 완료 이벤트 Outbox 저장 실패 - orderNumber={}, userId={}",
                    orderId, userId, e);
        }
    }

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handlePaymentFailed(PaymentFailedEvent event) {
        Long orderId = event.orderId();
        Long userId = event.userId();
        executeSafely("PAYMENT_FAILED", orderId, userId,
                () -> orderFacade.cancelOrderByPaymentFailure(orderId, userId));
    }

}
```
{% endtab %}

{% tab title="DataPlatformEventHandler" %}
```java
// 데이터 플랫폼 도메인에 대한 이벤트 핸들
@Component
@Slf4j
@RequiredArgsConstructor
public class DataPlatformEventHandler {

    /**
     * 주문 확정 데이터 플랫폼 전송 이벤트 처리
     */
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleOrderConfirmed(OrderConfirmedEvent event) {
        try {
            log.debug("주문 확정 데이터 플랫폼 전송 시작 - orderNumber: {}", event.orderNumber());

            OrderDataDto orderData = new OrderDataDto(
                    event.orderId(),
                    event.orderNumber(),
                    event.userId(),
                    OrderStatus.CONFIRMED,
                    event.originalTotalAmount(),
                    event.discountAmount(),
                    event.finalTotalAmount(),
                    ZonedDateTime.now(),
                    "ORDER_CONFIRMED"
            );

            boolean success = dataPlatformClient.sendOrderData(orderData);

            if (success) {
                log.info("주문 확정 데이터 플랫폼 전송 성공 - orderNumber: {}", event.orderNumber());
            } else {
                log.warn("주문 확정 데이터 플랫폼 전송 실패 - orderNumber: {}", event.orderNumber());
            }

        } catch (Exception e) {
            log.error("주문 확정 데이터 플랫폼 전송 중 예외 발생 - orderNumber: {}", event.orderNumber(), e);
        }
    }

    /**
     * 주문 취소 데이터 플랫폼 전송 이벤트 처리
     */
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleOrderCancelled(OrderCancelledEvent event) {
        try {
            log.debug("주문 취소 데이터 플랫폼 전송 시작 - orderNumber: {}", event.orderId());

            OrderDataDto orderData = new OrderDataDto(
                    event.orderId(),
                    event.orderNumber(),
                    event.userId(),
                    OrderStatus.CANCELLED,
                    event.originalTotalAmount(),
                    event.discountAmount(),
                    event.finalTotalAmount(),
                    ZonedDateTime.now(),
                    "ORDER_CANCELLED"
            );

            boolean success = dataPlatformClient.sendOrderData(orderData);

            if (success) {
                log.info("주문 취소 데이터 플랫폼 전송 성공 - orderNumber: {}", event.orderId());
            } else {
                log.warn("주문 취소 데이터 플랫폼 전송 실패 - orderNumber: {}", event.orderId());
            }

        } catch (Exception e) {
            log.error("주문 취소 데이터 플랫폼 전송 중 예외 발생 - orderNumber: {}", event.orderId(), e);
        }
    }
    

```
{% endtab %}
{% endtabs %}

E2E 테스트까지는 잘 돌았지만, 실제 운영 환경을 생각해 보니 한계가 뚜렷했습니다.

* 백오피스·분석·추천 시스템의 이벤트 소비도 같은 어플리케이션에서 해야 할까?
* 트래픽이 많아져도 잘 돌아갈까?
* 다른 서비스와는 어떤 방식으로 느슨하게 결합해야 할까?

**관심사 분리는 됐지만, 여러 서비스가 같은 사건을 공유해야 하는 문제가 남았습니다.**\
그래서 이번에는 **Kafka 이벤트 파이프라인**으로 확장해 보기로 했습니다.

이 글은 로컬 이벤트에서 배운 "**누군가 관심 있는 과거의 사건**"이라는 관점을, 확장된 구조에서도 유지하기 위해 거친 과정을 정리한 것입니다.

***

## 1장. Kafka 보장 원칙: At-Least-Once + At-Most-Once <a href="#id-1-kafka---at-least-once--at-most-once" id="id-1-kafka---at-least-once--at-most-once"></a>

Kafka를 도입하면서 가장 먼저 고민했던 건 **보장 수준**이었습니다. Kafka는 기본적으로 **At-Least-Once**를 제공하는데, 외부 데이터 파이프라인을 구성하면서 \
단일 서비스에서는 고려하지 않았던 것들이 갑자기 중요해졌습니다.

### Kafka에서 고려해야 할 기준

```
At-Least-Once (기본): 메시지 유실 절대 NO, 중복 가능
→ Producer 문제: DB 변경 OK + Kafka 실패 = 이벤트 유실 

At-Most-Once: 중복 절대 NO, 유실 가능
→ Consumer 문제: Kafka 재전달 = 같은 이벤트 2번 처리 

Exactly-Once: 유실도 중복도 NO (Transactions 필요)
→ 현실: 조합으로 구현 (Producer 최소1번 + Consumer 최대1번)
```

단일 서비스 구조에서는 이런 보장 수준을 고려하지 않았습니다. `PaymentEntity.completeWithEvent()`에서 `registerEvent()` 처리하면 간단했습니다.

```java
public void completeWithEvent() {
    complete();
    registerEvent(new PaymentCompletedEvent(/*...*/)); // 같은 트랜잭션
}
```

하지만 격리된 서비스로 관심사를 나누면서 신경 써야 할 사항이 생겼습니다. **카프카 활용의 핵심은 메시지를 잃지 않고, 단 한번만 처리되게 보장할 수 있는가**입니다.

#### Producer → Broker: 어떻게든 발행 (At Least Once)

Producer는 네트워크 지연, 장애가 있어도 메시지를 **최소 한 번은 Broker에 기록되도록 보장**해야 합니다.

어떤 상황에서도 **발행이 누락되면 안 된다**는 것이 기준입니다.

**Producer가 메시지를 못 보내는 경우는 무엇일까?**

1. **브로커의 장애가 났을 때 전송 자체 실패** (외부 요인으로 인한 전송 실패)
2. **내부 애플리케이션이 장애가 나서 이벤트 자체가 호출이 안 됨**
   * 만약 비즈니스 로직에서 발생되는 것이라면 카프카 발행 오류가 아니므로 **책임 X**
3. **카프카를 발행하는 내부 로직에서 오류 발생** (RTE, NPE 등 내부 비즈니스 오류)
   * 이 경우 **책임 O**

**그래서 이번에 Kafka를 구성할 때 Producer가 여러 번 발행하는 것은 우선순위가 아니었습니다.** \
중요한 건 **못 보내는 경우를 막는 것**이었습니다.

#### Consumer ← Broker: 어떻게든 한 번만 처리 (At Most Once)

Consumer는 같은 메시지가 여러 번 오더라도, **멱등하게 처리하여 최종 결과는 단 한 번만 반영되도록 보장**해야 합니다.

같은 메시지가 여러 번 들어와도 한 번만 처리되게 하는 것이 목표입니다.

**Consumer의 책임**:

1. 브로커에서 데이터를 잘 받아와 저장했는가?
2. 같은 이벤트가 네트워크 이슈로 동시에 들어와도 1건만 처리했는가?

**제3의 관점에서 보면 Consumer는 가장 마지막 후처리**이기 때문에 앞 단계에서 잘못돼도 책임이 명확하게 구분됩니다.

{% hint style="info" %}
컨슈머와 프로듀서 중 하나를 더 신경 써야 한다면 컨슈머라고 생각합니다.

데이터를 받아 가공·저장하고, 중복 처리를 막는 책임이 컨슈머에 있기 때문입니다.&#x20;
{% endhint %}

### 실제 구현에서 겪은 문제

**처음 시도: 의식의 흐름대로 kafkaTemplate 직통**

```
프로듀서: 기존 커머스 플랫폼 API
- PaymentCompletedEvent, LikeChangedEvent, ProductViewEvent 발행

컨슈머: 백오피스 서비스
- 상품의 구매, 좋아요, 조회에 대한 Metrics 집계

토픽: catalog-events(파티션 1개), order-events(파티션 1개)
```

```java
@EventListener
public void handlePaymentCompleted(PaymentCompletedEvent event) {
    orderFacade.confirmOrder(); // DB 변경
    kafkaTemplate.send("catalog-events", toJson(event)); // 바로 발행
}
```

기존 이벤트 핸들러에서 바로 Kafka로 발행하니 데이터가 잘 전달되는 것은 확인했습니다.

하지만 브로커를 끄고 이벤트를 발행해 보니 문제가 드러났습니다.

`kafkaTemplate.send()`가 네트워크나 서비스 내부 오류로 실패하면 그 이벤트는 그대로 유실됩니다.\
또 도메인 이벤트 핸들러가 Kafka 발행까지 직접 맡는 것도 책임이 과하다고 느꼈습니다.\
그래서 실패하면 재시도해서 최소 1번 발행을 보장할 수 있도록 \
아웃박스 패턴을 추가했습니다.

#### Outbox 패턴 적용

즉시 발행하는 대신, 아웃박스 테이블을 따로 만들어 이벤트가 발생하면 먼저 저장하도록 했습니다.

```java
@Entity
@Table(name = "outbox_event")
public class OutboxEventEntity {
    @Id
    private String eventId;
    
    @Column(name = "topic_name")
    private String topicName;
    
    @Column(name = "payload_json")
    private String payloadJson;
    
    @Enumerated(EnumType.STRING)
    private EventStatus status; // READY, SENT, FAILED
}
```

OrderEventHandler는 아래와 같이 구성했습니다.

```java
@Component 
@Slf4j 
@RequiredArgsConstructor
public class OrderEventHandler {
    
    @Async 
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handlePaymentCompleted(PaymentCompletedEvent event) {
        Long orderId = event.orderNumber();
        
        // 1. 주문 확정 처리
        executeSafely("PAYMENT_COMPLETED", orderId,
            () -> orderFacade.confirmOrderByPayment(orderId));
        
        // 2. Kafka 이벤트용 Outbox 저장
        try {
            savePaymentSuccessToOutbox(event);
        } catch (Exception e) {
            log.error("결제 완료 이벤트 Outbox 저장 실패 - orderNumber={}, userId={}", 
                orderId, event.userId(), e);
            // 별도 실패했을 때 저장 
        }
    }
}
```

저장된 이벤트는 OutboxRelayScheduler가 배치 단위로 발행합니다.

```java
@Scheduled(fixedDelay = 1000)
public void relayEvents() {
    List<OutboxEventEntity> readyEvents = 
        outboxRepository.findByStatus(READY, 1000);
    
    for (OutboxEventEntity event : readyEvents) {
        kafkaTemplate.send(event.topicName(), event.payload());
        event.markAsSent(); // 상태 업데이트
    }
}
```

발행에 실패한 이벤트는 스케줄러가 다시 시도해서 **최소 1번 발행을 보장**합니다.

지금까지의 구성은 다음과 같습니다.&#x20;

```
프로듀서: 커머스 API → Outbox → Kafka
토픽: catalog-events, order-events (파티션 1개)
```

이제 프로듀서가 발행한 이벤트를 컨슈머에서 멱등하게 처리하는 부분을 구현해야 했습니다.



## 2장. Consumer 멱등성: 중복 처리 방지 <a href="#id-2-consumer" id="id-2-consumer"></a>

Producer에서 Outbox 패턴으로 최소 1번 보장을 확보했지만, Consumer 쪽에서 새로운 문제가 생겼습니다.

Kafka의 At-Least-Once 특성상 **같은 메시지가 여러 번 전달될 수 있습니다**. 네트워크 재전달, Consumer 재시작 등으로 인해 동일 이벤트가 중복 수신되는 상황이 발생합니다.

**상황 예시**:

```
결제 완료 이벤트 1개 발행 → Kafka 재전달로 2번 수신
→ 상품 메트릭이 2배 증가 (판매량, 조회수 등)
→ 캐시가 잘못 업데이트
→ 분석 데이터 이슈
```

**앞에서 이야기한 것처럼 Consumer의 책임은:**

1. 브로커에서 데이터를 잘 받아와서 저장
2. **동일한 이벤트를 네트워크 이슈로 동시에 왔을 때도 1건만 처리**

#### 첫 시도: 예외 기반 중복 체크 (안티패턴)

가장 직관적인 방법으로 `event_handled` 테이블에 이벤트 ID를 저장하고 중복 체크를 했습니다.

```java
// 이벤트 관리 엔티티
@Entity
@Table(name = "event_handled")
@NoArgsConstructor(access = lombok.AccessLevel.PROTECTED)
@Getter
public class EventEntity {
    @Id
    @Column(name = "event_id", length = 36, nullable = false)
    private String eventId;

    @Column(name = "handled_at", nullable = false)
    private ZonedDateTime handledAt;

    private EventEntity(final String eventId, final ZonedDateTime handledAt) {
        this.eventId = eventId;
        this.handledAt = handledAt;
    }

    public static EventEntity create(final String eventId) {
        return new EventEntity(eventId, ZonedDateTime.now());
    }
}

```

```java
@KafkaListener(topics = "catalog-events")
public void handleCatalogEvents(String payload) {
    String eventId = extractEventId(payload);
    
    try {
        // 중복 체크 + 처리
        eventHandledRepository.save(EventHandledEntity.of(eventId));
        metricsService.incrementMetrics(payload); // 실제 메트릭 집계
    } catch (DataIntegrityViolationException e) {
        // 이미 처리된 이벤트 → 무시
        log.debug("중복 이벤트 무시: {}", eventId);
    }
}
```

**이 방식의 문제**&#x20;

* **예외 오버헤드**: 모든 이벤트마다 예외 발생 가능성이 존재
* **DB 부하 증가**: 초당 수천 이벤트 → DB 쓰기가 매번 발생 (20000개 이벤트 매번 db 처리)

#### 2단계 멱등성 처리 (메모리 + DB)

&#x20;DB에서 바로 확인하던 방식을 메모리 캐시(1차) + DB 확인(2차)로 바꿨습니다.

```java
@Service
@Slf4j
public class MetricsService {
    
    // 메모리 캐시
    private final ConcurrentHashMap<String, Boolean> processedEvents 
        = new ConcurrentHashMap<>();
    
    private final EventHandledRepository eventHandledRepository;
    
    public boolean tryMarkHandled(String eventId, String payload) {
        // 1단계: 메모리 캐시 확인 (빠른 경로)
        if (processedEvents.containsKey(eventId)) {
            log.debug("이미 처리된 이벤트 (메모리): {}", eventId);
            return false;
        }
        
        // 2단계: DB 확인 (느린 경로)
        if (eventHandledRepository.existsById(eventId)) {
            processedEvents.put(eventId, true); // 캐시 업데이트
            log.debug("이미 처리된 이벤트 (DB): {}", eventId);
            return false;
        }
        
        // 3단계: 새로운 이벤트 처리
        try {
            processMetrics(payload); // 실제 메트릭 집계
            eventHandledRepository.save(EventHandledEntity.of(eventId));
            processedEvents.put(eventId, true); // 캐시 추가
            return true;
        } catch (Exception e) {
            log.error("이벤트 처리 실패: {}", eventId, e);
            return false;
        }
    }
    
    private void processMetrics(String payload) {
        // 상품 메트릭 집계, 캐시 업데이트 등
        // 동시성 제어는 다음 장에서
    }
}
```

#### Consumer 설정: 배치 + 수동 커밋

중복 체크 성능을 높이기 위해 Consumer도 배치 처리로 바꿨습니다.

```java
@KafkaListener(
    topics = {"catalog-events"}, 
    containerFactory = "batchListenerContainerFactory"
)
public void handleCatalogEventsBatch(List<ConsumerRecord<String, String>> records) {
    for (ConsumerRecord<String, String> record : records) {
        String eventId = extractEventId(record.value());
        if (safelyProcess(eventId, record.value())) {
            log.debug("신규 이벤트 처리 완료: {}", eventId);
        }
    }
    // 배치 단위 수동 커밋
    acknowledgment.acknowledge();
}
```

**KafkaConfig 주요 설정**:

```java
@Bean(name = "batchListenerContainerFactory")
public ConcurrentKafkaListenerContainerFactory<String, String> batchFactory() {
    ConcurrentKafkaListenerContainerFactory<String, String> factory = 
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(consumerFactory());
    factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL);
    factory.setBatchListener(true);
    factory.setConcurrency(3);
    return factory;
}
```

**Consumer 설정 포인트**:

```yaml
max.poll.records=3000 (배치 크기)
enable.auto-commit=false (수동 커밋)
session.timeout.ms=60s (안정적 재연결)
```

컨슈머의 멱등성을 처리하고 나니, 다음은 **동시성 제어**가 고민이었습니다.



## 3장. 동시성 제어: 메모리 락 <a href="#id-3---redis" id="id-3---redis"></a>

멱등성으로 중복 처리는 해결했지만, **동시성 문제**가 새롭게 등장했습니다. \
같은 상품에 대한 좋아요/판매 이벤트가 동시에 들어오면 메트릭이 꼬일 수 있습니다.

#### 메모리 락 도입

동시성 처리 기법은 이전 글에서 비교해 봤고, 그 결과에 따라\
**ConcurrentHashMap + ReentrantLock**을 적용했습니다. \
(관련 글: [멱등성에서 시작해 동시성까지 제어해야 할 문제를 정의](concurrency_idempotent.md))

```java
@Service
public class MetricsService {
    private final ConcurrentHashMap<Long, ReentrantLock> productLocks 
        = new ConcurrentHashMap<>();
    
    public void applyLikeDelta(Long productId, int delta) {
        ReentrantLock lock = productLocks.computeIfAbsent(productId, 
            k -> new ReentrantLock());
        
        if (lock.tryLock(100, TimeUnit.MILLISECONDS)) {
            try {
                metricsTransactionService.applyLikeDelta(productId, delta);
            } finally {
                lock.unlock();
            }
        } else {
            log.warn("락 획득 실패 - 스킵: {}", productId);
        }
    }
}
```

락 객체가 쌓이지 않도록 정리 메서드도 추가했습니다.

```java
public void cleanupLocks() {
    productLocks.entrySet().removeIf(entry -> {
        ReentrantLock lock = entry.getValue();
        return !lock.isLocked() && !lock.hasQueuedThreads();
    });
}
```





## 마무리: Kafka 적용 회고 <a href="#kafka--1" id="kafka--1"></a>

**처음에 던졌던 질문을 다시 보면**

* 백오피스·분석·추천 시스템의 이벤트 소비도 같은 어플리케이션에서 해야 할까?
* 트래픽이 많아져도 잘 돌아갈까?
* 다른 서비스와는 어떤 방식으로 느슨하게 결합해야 할까?

"이벤트는 누군가 관심 있는 과거의 사건"이라는 이전 글의 관점을 Kafka로 확장하면서, \
가장 먼저 고민했던 건 **보장 수준**이었습니다.

#### 단계별로 정리하면

**1단계**: 직통 `kafkaTemplate.send()` → **유실 + 중복** 문제 발견

* DB 변경 성공 + Kafka 실패 = 이벤트 유실 가능성 존재
* At-Least-Once 재전달 = 메트릭 2배 증가

**2단계**: Outbox 패턴 → **Producer 최소1번 보장**

* orderFacade.confirmOrder() + Outbox 저장 = 같은 트랜잭션
* 브로커 다운되어도 DB에 이벤트 남음 → 배치 기반 재시도 로직을 통해 최소 한번 발행 보장

**3단계**: Consumer 멱등성 → **최대 1번만 처리**

* 메모리와 DB 2단계 확인으로 예외 처리 오버헤드 제거
* event\_handled 테이블로 추적성 확보
* 수동 커밋과 배치 처리로 리소스 사용 최소화

#### 현재 아키텍처 흐름

```
커머스 API
  ↓ PaymentEntity.registerEvent()
  ↓ OrderEventHandler (@AFTER_COMMIT)
  ↓ Outbox 저장 (트랜잭션 내)
  ↓ OutboxRelayScheduler (1000개 배치)
  ↓ Kafka (catalog-events, order-events)
  ↓ 백오피스 배치 컨슈머 (3000개)
  ↓ 2단계 멱등성 + 메모리 락
  ↓ Metrics DB + Cache
```

#### 배운 점

1. **성능보다 보장이 먼저였다**: 메시지 유실을 가장 먼저 막아야 했고, 그래서 Outbox를 택했습니다.
2. **트랜잭션 경계가 중요했다**: DB 변경과 이벤트 저장은 같은 트랜잭션에 묶어야 합니다.
3. **Consumer가 더 중요했다**: Producer 쪽 실패는 재시도로 복구할 수 있지만, 최종 결과는 Consumer가 책임집니다.
4. **한 번에 바꾸지 않았다**: 직통 → Outbox → 멱등성 → 배치 → 동시성 순서로 하나씩 개선했습니다.

**특히 Consumer 멱등성에서 배운 것**:

```
"제3의 관점에서 Consumer는 가장 마지막 후처리"
→ 앞 단계 실패해도 책임 명확
→ 브로커 데이터 잘 받고, 중복 1건만 처리
```

지금 상황에 맞는 아키텍처를 계속 검증하고 개선해 나가는 과정이 중요하다는 걸 \
이번 작업을 통해 배웠습니다.
