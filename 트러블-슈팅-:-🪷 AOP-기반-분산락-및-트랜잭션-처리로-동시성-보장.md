**문제 인식**

1. **동시성 문제** : 분산 환경에서 일반 트랜잭션 처리만으로 데이터 정합성이 보장되지 않음
2. **분산락에 적합한 트랜잭션 처리 필요** : 분산락 해제 시점과 트랜잭션 커밋 시점을 정확하게 처리해주지 않는다면 여전히 dirty read 발생
3. **한 메서드에 관심사 중복** : 비즈니스 로직에서 분산락 획득 및 반납의 책임까지 짐

**해결 방안**

- 기능 : RDB 에 접근하는 트랜잭션 생명주기가 redis 분산락 획득 기간 내에 수행완료되도록 구성하고 이를 AOP 모듈화 하기
    - 입력 :
        1. 분산 락 키(`promotion:lock:{promotionId}`)와 `waitTime`, `leaseTime`.
        2. RDB에 접근하여 데이터를 처리하는 비즈니스 로직.
    - 출력 :
        1. RDB 트랜잭션 작업 완료 여부
        2. 락 획득 성공 여부
- 예상 결과 :
    1. 데이터 정합성 보장
        - 동일한 리소스에 대해 동시에 실행되는 트랜잭션 간의 충돌 방지.
        - 분산 환경에서도 데이터 일관서 유지
    2. 동시성 관리 향상
        - 락 기반으로 동시성 제어하여 예상치 못한 업데이트 오류 방지
        - 특히 프로모션, 쿠폰 발급 등 경쟁 상태가 높은 비즈니스 시나리오에서 유용
    3. 비즈니스 로직 단순화
        - 락 및 트랜잭션 관리 로직이 AOP로 통합되면서 비즈니스 코드가 간결해짐.

**제약조건**

1. 기술적 제약
    - leaseTime이 지나기 전에 트랜잭션이 완료되지 않으면 락이 해제되면서 데이터 정합성 문제가 발생할 수 있고 트랜잭션의 실행 시간이 항상 예측 가능하지 않아서 설정이 까다로움.
    - 락 사용시 동시 처리량이 제한되므로 고성능 트랜잭션 환경에서는 성능 병목이 발생할 가능성이 있음.
2. 비즈니스적 제약
    - 락 획득 대기 및 트랜잭션 처리 시간으로 인해 사용자 응답 속도가 느려질 가능성.
    - 락 획득 실패 시 사용자 요청을 재시도하거나 적절히 처리하는 비즈니스 로직 추가 필요.

**구현**

- **로직 흐름**
    - `@DistributedLock` 가 붙은 메서드를 타겟 객체로 인식
    - 어노테이션 파라미터로 전달받은 SpringEL 표현식으로 분산락에 사용할 키를 생성
    - 분산락 획득 시도
    - 획득 성공 시 `AopTransaction` 을 활용해 타겟객체 로직을 새 트랜잭션 안에서 실행
    - 실행이 완료되고 트랜잭션이 종료된 후에 락을 반납
    
- **구현 상세**
    - `@interface DistributedLock` : 분산락 적용을 의미하는 커스텀 어노테이션
        - @interface DistributedLock
            
            ```java
            package com.templlo.service.program.global.aop.distributed_lock;
            
            import java.lang.annotation.ElementType;
            import java.lang.annotation.Retention;
            import java.lang.annotation.RetentionPolicy;
            import java.lang.annotation.Target;
            
            @Target(ElementType.METHOD)
            @Retention(RetentionPolicy.RUNTIME)
            public @interface DistributedLock {
                /**
                 * key 유형
                 */
                DistributedLockKey keyType();
            
                /**
                 * 구체적인 식별자를 표현하는 Spring Expression Language
                 */
                String idSpEL() default "";
            
                /**
                 * 락 획득을 위해 기다릴 최대 시간
                 */
                long maxWaitTime() default 5L;
            
                /**
                 * 락을 소유하고 있을 최대 시간
                 * : 이 시간이 지나면 자동으로 락을 해제(반납)한다
                 */
                long maxLeaseTime() default 3L;
            }
            
            ```
            
    - `class DistributedLockAop` : AOP 주요 로직.
        - 주요 내용 : 분산락 키 정의. 분산락을 획득, 해제. 트랜잭션 범위 설정
        - class DistributedLockAop
            
            ```java
            package com.templlo.service.program.global.aop.distributed_lock;
            
            import com.templlo.service.program.validation.CustomSpELParser;
            import lombok.RequiredArgsConstructor;
            import org.aspectj.lang.ProceedingJoinPoint;
            import org.aspectj.lang.annotation.Around;
            import org.aspectj.lang.annotation.Aspect;
            import org.aspectj.lang.reflect.MethodSignature;
            import org.redisson.api.RLock;
            import org.redisson.api.RedissonClient;
            import org.springframework.stereotype.Component;
            
            import java.util.concurrent.TimeUnit;
            
            @Aspect
            @Component
            @RequiredArgsConstructor
            public class DistributedLockAop {
                private static final String LOCK_PREFIX = "lock:";
            
                private final RedissonClient redissonClient;
                private final AopTransaction aopTransaction;
            
                /**
                 * DistributedLock 어노테이션이 달린 메서드의 작업 전/후로 redis 분산락을 적용
                 */
                @Around("@annotation(com.templlo.service.program.global.aop.distributed_lock.DistributedLock)")
                public Object lock(final ProceedingJoinPoint joinPoint) throws Throwable {
                    MethodSignature signature = (MethodSignature) joinPoint.getSignature();
                    DistributedLock lockAnnotation = signature.getMethod().getAnnotation(DistributedLock.class);
            
                    String key = getKey(joinPoint, lockAnnotation, signature);
                    RLock rLock = redissonClient.getLock(key);
                    try{
                        if (!isAvailable(rLock, lockAnnotation)) {
                            return false;
                        }
                        return aopTransaction.proceedWithTransaction(joinPoint);
                    } finally {
                        rLock.unlock();
                    }
                }
            
                /**
                 * 락을 적용할 키 생성
                 */
                private String getKey(ProceedingJoinPoint joinPoint, DistributedLock lockAnnotation, MethodSignature signature) {
                    return LOCK_PREFIX + lockAnnotation.keyType().getKeyName() + CustomSpELParser.getDynamicValue(lockAnnotation.idSpEL(), joinPoint, signature);
                }
            
                /**
                 * 락 획득 시도
                 */
                private boolean isAvailable(RLock rLock, DistributedLock lockAnnotation) throws InterruptedException {
                    return rLock.tryLock(lockAnnotation.maxWaitTime(), lockAnnotation.maxLeaseTime(), TimeUnit.SECONDS);
                }
            }
            
            ```
            
    - `enum DistributedLockKey` : 분산락 키를 정의하는 enum 클래스
        - enum DistributedLockKey
            
            ```java
            package com.templlo.service.program.global.aop.distributed_lock;
            
            import lombok.Getter;
            
            @Getter
            public enum DistributedLockKey {
                TEMPLE_STAY_PROGRAM_CAPACITY_PREFIX("temple-stay:capacity:");
            
                private final String keyName;
            
                DistributedLockKey(String keyName) {
                    this.keyName = keyName;
                }
            }
            
            ```
            
    - `class AopTransaction` : AOP 에서 타겟 객체 실행 시 트랜잭션을 새로 생성하여 사용하도록 하는 클래스 (트랜잭션 커밋 시점을 제한하기 위함)
        - class AopTransaction
            
            ```java
            package com.templlo.service.program.global.aop.distributed_lock;
            
            import org.aspectj.lang.ProceedingJoinPoint;
            import org.springframework.stereotype.Component;
            import org.springframework.transaction.annotation.Propagation;
            import org.springframework.transaction.annotation.Transactional;
            
            @Component
            public class AopTransaction {
            
                @Transactional(propagation= Propagation.REQUIRES_NEW)
                public Object proceedWithTransaction(ProceedingJoinPoint joinPoint) throws Throwable {
                    return joinPoint.proceed();
                }
            }
            
            ```
            
    - `class CustomSpELParser` : SpringEL 표현식을 파싱 클래스. 커스텀 어노테이션에 메서드의 파라미터를 인자로 전달하기 위해 SpringEL 표현식을 파싱하여 런타임 시점에 파라미터값을 가져오는 역할
        - class CustomSpELParser
            
            ```java
            package com.templlo.service.program.global.aop.distributed_lock;
            
            import org.aspectj.lang.ProceedingJoinPoint;
            import org.aspectj.lang.reflect.MethodSignature;
            import org.springframework.expression.ExpressionParser;
            import org.springframework.expression.spel.standard.SpelExpressionParser;
            import org.springframework.expression.spel.support.StandardEvaluationContext;
            
            public class CustomSpELParser {
            
                public static Object getDynamicValue(String el, ProceedingJoinPoint joinPoint, MethodSignature signature) {
                    Object[] args = joinPoint.getArgs();
                    String[] parameterNames = signature.getParameterNames();
            
                    ExpressionParser parser = new SpelExpressionParser();
                    StandardEvaluationContext context = new StandardEvaluationContext();
            
                    for(int i=0; i<parameterNames.length; i++) {
                        context.setVariable(parameterNames[i], args[i]);
                    }
            
                    return parser.parseExpression(el).getValue(context, Object.class);
            
                }
            }
            
            ```
            

**결과**

- 해결 과정
    - RDB 트랜잭션과 Redis 분산 락의 조화를 위해 트랜잭션 작업 시간 제어
    - 분산락 로직을 AOP 모듈로 분리하여 트랜잭션 완료 시점 처리를 포함하도록 구현
    - Redis 락의 leaseTime을 조정해 락 만료 전 트랜잭션이 완료되도록 제한.
    - 락 실패 시 적절한 예외 처리로 동시성 문제 방지.
- 성과
    - 동시성 제어 : 데이터 정합성 보장. 분산락 획득 후 새 트랜잭션이 시작되며, 트랜잭선 종료 후에 락이 반납됨을 보장
    - 관심사 분리 : 분산락에 대한 관심사를 AOP 로 분리하여 모듈화
    - 락 만료로 인한 충돌 방지.
    - 트랜잭션 작업이 Redis 락 범위 내에서 안전하게 수행됨.
- 더 발전시킬 부분 :
    - 추적 및 모니터링
        - 락 획득 및 해제에 대한 메트릭을 수집해 시스템 성능 분석
    - 유틸리티 확장
        - Redis 락과 트랜잭션 관리 로직을 표준화해 다른 도메인에서도 재사용.