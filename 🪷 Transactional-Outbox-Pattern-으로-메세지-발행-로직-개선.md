**문제 인식**

1. **한 메서드에 관심사 중복** : 비즈니스 로직에서 메세지 발행의 책임까지 짐
2. **메세지 유실** : kafka 에 메세지가 발행되는 과정에서 장애 발생 시 메세지 유실 가능, 재시도 불가
3. **이벤트 발행과 트랜잭션 간 일관적인 처리 보장 불가** : 트랜잭션의 성공적으로 종료되지 않았음에도 이벤트가 발행됨

**해결 방안 구체화**

- 기능 : 리뷰 생성 이벤트를 Outbox 테이블에 저장하고, 비동기로 처리하며, 상태를 업데이트하여 신뢰성을 보장한다.
    - 입력 :
        1. `eventType` : 이벤트의 종류
        2. `reviewId` : 이벤트와 연관된 리뷰 ID
        3. `payload` : JSON 형식으로 직렬화된 이벤트 데이터.
    - 출력 :
        1. 저장된 Outbox 
        2. 상태가 Published 또는 Failed로 업데이트
- 예상 결과 :
    1. 리뷰 생성 이벤트가 Outbox 테이블에 저장된다.
    2. Outbox 상태가 성공적으로 `PUBLISHED`로 변경되거나, 실패 시 `FAILED`로 변경된다.
    3. 상태 변경 시 로그가 정확히 기록된다.

**구현**

- 로직 흐름
    1. 리뷰가 생성되면 관련 정보를 바탕으로 이벤트 DTO를 생성한다.
    2. 이벤트 DTO를 JSON으로 직렬화하고 Outbox 테이블에 저장한다.
    3. 저장된 이벤트는 외부 시스템으로 전달되고, 성공 여부에 따라 상태를 업데이트한다.
- 구현 상세
    1. Outbox 엔티티는 이벤트를 저장하고 상태 관리
    2. Outbox 서비스는 저장, 상태 업데이트, 로그 관리 담당
    3. 트랜잭션 실패 시 상태 업데이트 로직은 별도 트랜잭션으로 처리
- 코드
    - `ReviewOutEntity` : 이벤트를 저장하고 상태 관리
        
        ```java
        @Entity
        @Table(name = "review_outbox")
        public class ReviewOutbox {
        
            @Id
            @GeneratedValue(strategy = GenerationType.IDENTITY)
            private Long id;
        
            @Column(nullable = false)
            private String eventType;
        
            @Column(nullable = false)
            private UUID reviewId;
        
            @Enumerated(EnumType.STRING)
            @Column(nullable = false)
            private EventStatus status;
        
            @Column(nullable = false, columnDefinition = "TEXT")
            private String payload;
        
            @Column(nullable = false)
            private LocalDateTime createdAt;
        
            private LocalDateTime updatedAt;
        
            // 생성자 및 빌더 메서드
            public static ReviewOutbox create(String eventType, UUID reviewId, String payload) {
                return new ReviewOutbox(eventType, reviewId, payload);
            }
        
            public void markAsPublished() {
                this.status = EventStatus.PUBLISHED;
                this.updatedAt = LocalDateTime.now();
            }
        
            public void markAsFailed() {
                this.status = EventStatus.FAILED;
                this.updatedAt = LocalDateTime.now();
            }
        }
        ```
        
    - `ReviewOutboxService` : 저장, 상태 업데이트, 로그 관리
        
        ```java
        @Slf4j
        @Service
        @RequiredArgsConstructor
        public class ReviewOutboxService {
        
            private final ReviewOutboxRepository outboxRepository;
            private final ObjectMapper objectMapper;
        
            public void saveEvent(ReviewOutbox outbox) {
                outboxRepository.save(outbox);
                log.info("Outbox saved successfully");
            }
        
            @Transactional(propagation = Propagation.REQUIRES_NEW)
            public void updateStatus(UUID reviewId, boolean success) {
                ReviewOutbox outbox = outboxRepository.findByReviewId(reviewId)
                    .orElseThrow(NotFoundException::new);
        
                log.info("Current status before update: {}", outbox.getStatus());
        
                if (success) {
                    outbox.markAsPublished();
                } else {
                    outbox.markAsFailed();
                }
        
                log.info("Current status after update: {}", outbox.getStatus());
            }
        }
        ```
        
    - `publishReviewCreatedEvent`
        
        ```java
        private void publishReviewCreatedEvent(String loginId, Review review) {
            try {
                ReviewCreatedEventDto eventDto = ReviewCreatedEventDto.of(loginId, review);
                String jsonData = objectMapper.writeValueAsString(eventDto);
        
                ReviewOutbox outbox = ReviewOutbox.create(ProducerTopic.REVIEW_CREATED.getTopic(), review.getId(), jsonData);
                reviewOutboxService.saveEvent(outbox);
            } catch (Exception ex) {
                log.error("Failed to save outbox message: {}", ex.getMessage());
                throw new RuntimeException("Failed to process event", ex);
            }
        }
        ```
        

**결과**

- 해결 과정
    - Outbox 패턴을 구현하여 이벤트 처리 중 발생할 수 있는 데이터 누락 문제 방지.
    - 트랜잭션 분리를 통해 이벤트 저장 및 상태 업데이트가 서로 간섭하지 않도록 처리.
- 성과
    - 이벤트 처리의 신뢰성 확보
    - 실패한 이벤트를 재처리할 수 있는 기반 마련
    - 비즈니스 로직에서 메세지 발행 관심사 분리
- 더 발전시킬 부분
    - 실패 이벤트를 자동으로 재처리하는 메커니즘 추가
    - 이벤트 처리 상태를 대시보드로 시각화