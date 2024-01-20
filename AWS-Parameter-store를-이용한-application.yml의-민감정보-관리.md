## 기존 상황
- application.yml 파일 내의 Naver API , Slack WebHook URL 값을 넣지 않고 Github에 Push 진행
- EC2에 배포하고 실행하는 과정에서 application.yml에 누락된 값들을 다시 넣어주고 빌드 및 실행했음

→ 값이 수정되거나 로직이 변경 되었을 때 yml 파일 관련해서 신경 써야할 부분들이 존재

<br>

## Parameter store
- 무료다.
- 키-값 쌍으로 값을 저장한다.
- KMS를 이용해 암호화된 값을 저장할 수 있다.
- IAM을 이용해 일부 사용자만 접근할 수 있도록 설정할 수 있다.
- 값에 대한 변경 이력까지 저장하고 있다.
- 사용 방법이 간단하며 관리가 쉽다.

1) build.gradle 설정
```
// Spring Boot 3.2.x 에서는 aws-dependencies:3.1.0 사용 
implementation platform("io.awspring.cloud:spring-cloud-aws-dependencies:3.1.0")
implementation 'io.awspring.cloud:spring-cloud-aws-starter-parameter-store'
```

<br>

2) paramter store내에 시크릿값 관리할 변수 생성

<img width="1141" alt="image" src="https://github.com/park0jae/HaruNews/assets/84398970/4ee07f7b-ddcb-4e0e-9b41-d02a963257ed">

<br>
<br>

3) application.yml 설정

```
config:
  type: aws-parameterstore:/config/example/

logging:
  level:
    org.hibernate.SQL: DEBUG

spring:
  config:
    import: ${config.type}

  naver:
    client-id: ${naver.client-id}
    client-secret: ${naver.client-secret}

  slack:
    url: ${slack-url}
```

<br>

4) AWS IAM 역할 생성
- 엔터티 유형으로는 AWS 서비스 선택, 사용 사례는 EC2 선택
- 추가할 권한은 AmazonSSMReadOnlyAccess 정책이다.
- 역할 이름은 내가 잘 기억할수 있도록 설정하자. Ex) ec2-readOnly-parameter-store

<br>

5) EC2에 IAM 역할 부여
- IAM을 생성했으므로 EC2에 IAM 역할을 부여하자.
- EC2 서비스에 들어간 후, 인스턴스 탭을 누른다.
- parameter store를 사용할 EC2에 대고 마우스 우클릭을 누르면 여러 옵션이 뜨는데 거기서 보안 -> IAM 역할수정 을 연달아서 클릭
- 위에서 생성한 IAM 역할을 부여하자.

적용 이후, 배포하고 실행한 결과 잘 실행되는 것을 확인할 수 있었다.