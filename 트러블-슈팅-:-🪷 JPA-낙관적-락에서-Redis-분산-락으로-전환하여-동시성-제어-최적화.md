<p>낙관적 락은 동시성 제어를 위한 방식으로, 데이터 충돌이 자주 발생하지 않을 것으로 예상하는 환경에서 사용한다. 데이터의 상태를 갱신할 때, 별도의 잠금 없이 데이터를 읽고, 갱신 시점에 충돌을 확인하는 방식을 채택한다.</p>
<p>우선, 잠금 없이 동작하므로 잠금으로 인한 데드락 문제가 없다. 또한 데이터 읽기 성능이 뛰어나다. 하지만 충돌이 발생한다면 롤백과 재처리를 반복해야 하므로 성능이 저하되고 트랜잭션 충돌 감지만 가능하다.</p>
<h3>낙관적 락의 작동 원리</h3>
<ol>
<li>데이터 읽기: 클라이언트가 데이터를 읽어옴.
이때, 버전 번호(version)이나 타임스탬프와 같은 충돌 감지용 정보를 함께 가져옴.</li>
<li>데이터 수정: 클라이언트가 데이터를 수정한 후, 데이터를 업데이트 요청.</li>
<li>충돌 감지: 업데이트 시점에 클라이언트가 제공한 버전 번호와 데이터베이스의 버전 번호를 비교.
두 버전이 동일하면 업데이트 성공.
버전이 다르면 충돌로 간주하여 OptimisticLockException 또는 StaleObjectStateException 발생.</li>
<li>버전 증가: 업데이트 성공 시, 데이터의 버전 번호를 증가.</li>
</ol>
<p>이러한 낙관적 락은 JPA에서 어노테이션으로 쉽게 처리할 수 있다.</p>
<h3>@Version 사용의 목적</h3>
<p>@Version는 위에서 설명한 것처럼 JPA에서 낙관적 락을 구현하기 위해 사용하는 어노테이션이다.
여러 스레드/트랜잭션에서 동일한 데이터를 동시에 업데이트할 때, 데이터 충돌을 방지하고 만약 데이터 충돌이 발생한다면 OptimisticLockException이 발생한다.</p>
<h3>@Version의 작동 원리</h3>
<ol>
<li>데이터베이스에 버전 컬럼 추가: 보통 Integer 또는 Long 타입.</li>
<li>업데이트 시 검증: SELECT 쿼리로 데이터를 읽어올 때 버전 번호를 함께 가져온다. UPDATE 쿼리를 실행할 때, 현재 버전과 DB의 버전을 비교.</li>
<li>버전이 다르면 충돌로 간주하여 예외를 발생시킨다.</li>
<li>성공적인 업데이트 시 버전 증가: 업데이트가 성공하면 DB의 버전 번호가 증가.</li>
</ol>
<h3>OptimisticLockException</h3>
<p>주로 동시성 제어 문제에서 발생하는 오류다. 이는 한 트랜잭션에서 엔티티를 수정하거나 삭제한 후 다른 트랜잭션에서 이를 다시 저장할 때 발생한다.</p>
<p>하지만 나는 낙관적 락을 위해 @Version을 사용하다가 없앴다. 그 이유는 간단하다. 복잡했다.
낙관적 락 처리 로직을 관리하기 위해 추가 코드 작성이 필요하고 다중 트랜잭션이 데이터베이스 충돌 시 처리 복잡성이 증가한다고 느꼈다. 이를 위해 대체적인 방안으로 Redis 분산 락과 직접 쿼리 제어를 통해 동시성 문제를 해결했다.</p>
<pre><code>@Entity
public class Promotion {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private UUID promotionId;

    @Version // 낙관적 락을 위한 버전 필드
    private Long version;

    private String name;
    private String type;
    private Integer totalCoupons;
    private Integer issuedCoupons;
    private Integer remainingCoupons;

    // 기타 필드와 메서드 생략
}

</code></pre>
<pre><code>@Transactional
public Promotion updatePromotion(UUID promotionId, String newName) {
    Promotion promotion = promotionRepository.findById(promotionId)
        .orElseThrow(() -&gt; new IllegalArgumentException(&quot;프로모션을 찾을 수 없습니다.&quot;));

    promotion.setName(newName);
    promotionRepository.save(promotion); // 업데이트 시 버전 검증 수행
    return promotion;
}

</code></pre>
<pre><code>OptimisticLockException:
다중 트랜잭션이 동일한 데이터를 동시에 수정하려고 할 때 발생.

org.hibernate.StaleObjectStateException:
JPA가 버전 검증에 실패했을 때 발생.

Detached Entity Issue:
엔티티가 영속성 컨텍스트에서 분리된 상태에서 버전을 관리하려 할 때 발생.

</code></pre>
<p>로그를 요약하면 이러한 에러들이 나왔다.
@Version 필드를 제거했고 필요한 경우 Redis 분산 락으로 동시성 문제를 해결했다.</p>
<pre><code>@Transactional
public Promotion updatePromotion(UUID promotionId, String newName) {
    String lockKey = &quot;promotion:lock:&quot; + promotionId;
    RLock lock = redissonClient.getLock(lockKey);

    try {
        if (!lock.tryLock(10, 5, TimeUnit.SECONDS)) {
            throw new IllegalStateException(&quot;현재 다른 사용자가 프로모션을 수정 중입니다.&quot;);
        }

        Promotion promotion = promotionRepository.findById(promotionId)
            .orElseThrow(() -&gt; new IllegalArgumentException(&quot;프로모션을 찾을 수 없습니다.&quot;));

        promotion.setName(newName);
        return promotionRepository.save(promotion);
    } finally {
        if (lock.isHeldByCurrentThread()) {
            lock.unlock();
        }
    }
}
</code></pre>
<h3><strong>@Version의 유무에 따른 차이점</strong></h3>

구분 | @Version 사용 | @Version 제거
-- | -- | --
장점 | - 낙관적 락을 통한 동시성 제어<br>- DB 수준에서 충돌 감지 | - Redis 기반으로 더 강력한 분산 환경에서 동시성 제어 가능
단점 | - 충돌 시 에러 발생<br>- 처리 복잡성 증가 | - 추가 코드 필요<br>- Redis 장애 시 동작 영향 가능
적합한 상황 | - 단일 인스턴스 또는 중앙 DB 환경<br>- 낮은 트랜잭션 충돌율 | - 분산 환경<br>- 높은 트랜잭션 충돌율


<hr>
<h3><strong>결론</strong></h3>
<ul>
<li><code>@Version</code>은 JPA 내장 기능으로 낙관적 락을 지원하지만, 분산 시스템에서 Redis 락처럼 외부 도구를 활용한 방식이 더 적합한 경우가 있다.</li>
<li>Redis 분산 락은 더 세밀한 제어와 높은 확장성을 제공하며, <strong>프로젝트의 요구사항에 더 잘 부합</strong>했기 때문에 변경했다.</li>
</ul>
<!-- notionvc: c409c358-48b8-4589-b248-5438d10527a5 -->