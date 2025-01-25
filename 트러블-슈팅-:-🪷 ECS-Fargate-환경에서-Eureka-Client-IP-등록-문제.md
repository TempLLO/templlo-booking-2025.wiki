- **🪷 ECS Fargate 환경에서 Eureka Client IP 등록 문제**
    
    **문제 상황**
    
    gateway에서 다른 마이크로서비스 요청 시 500 에러 발생.
    ![ECS Fargate 1](https://github.com/user-attachments/assets/d1c39e41-cb4e-4811-a6ce-54b8347fb625)

    `java.net.ConnectException: finishConnect(..) failed: Connection refused`
    

    

    Eureka에 등록된 각 서비스들의 주소를 확인해보니 `169.254.172.2` 로 동일한 주소로 설정되어 있었음. 
    
    이는 각 서비스가 배포된 public, private ip 주소와도 달랐음. 
    
    **원인**
    
    배포된 서비스의  private IP가 등록되어야 하는데, AWS ECS 태스크의 내부 DNS 확인용 IP(컨테이너 내부 IP)가 등록되고 있었음. 
    
    **해결방안**
    
    EurekaInstanceConfig Bean 설정: 현재 컨테이너의 private IP 주소를 Eureka에 등록하는 클래스
    
    ```java
    @Configuration
    @Profile("prod")
    public class EcsConfig {
    
        @Bean
        public EurekaInstanceConfigBean eurekaInstanceConfig(InetUtils inetUtils) {
           EurekaInstanceConfigBean config = new EurekaInstanceConfigBean(inetUtils);
           String ip = null;
           try {
              ip = InetAddress.getLocalHost().getHostAddress();
           } catch (UnknownHostException e) {
              e.printStackTrace();
           }
    
           config.setIpAddress(ip);
           config.setPreferIpAddress(true);
           config.setNonSecurePort(19010);
    
           return config;
        }
    
    }
    ```
    
    **결과**
    
    정상적으로 서비스가 등록되고, 호출 응답을 받을 수 있었음. 
    
![ECS Fargate 2](https://github.com/user-attachments/assets/b907b2c9-3b69-4801-9035-b0b0153bcc31)

![ECS Fargate 3](https://github.com/user-attachments/assets/2a08ad5c-4e54-4ecf-a509-c8002ab064b1)
