# [프로젝트 마일스톤](https://github.com/f-lab-edu/SSKA/milestones)


### <u>phase 1</u>

- **프로젝트 세팅**
   - 문서작업(UseCasem ProtoType, Branch Strategy 등)
   - Issue Template, Pull Request Template 적용
   - CI 적용
   - Docker compose 적용
   - 테스트용 H2 DB 적용
   - Fixture 적용
   - Flyway 적용
   - JPA 적용

<br>

### <u>phase 2</u>

- **고객 구현**
- **API 화**
- **오버부킹 (동시성이슈) 이슈 해결 고민** 
- **유효성 검사** → 좌석을 예약하고 싶은데 이미 선점된 좌석이라든지, 예약할 수 있는 시간이 아니라든지 등등..

<br>

### <u>phase 3</u>

- **NBP →** 실제 애플리케이션 배포
- **LB, DNS** → 로드 벨런서랑 DNS로 실제 IP로 접근하는 것이 아닌 도메인 주소로 접근을 해서 API로 호출 해서 받아볼 수 있게끔 한다.
- **CD**
- **auto scaling** → 트레픽이 조금 많이 들어오더라도 한 서버에 부하가 몰리는게 아니라 분산해서 처리할 수 있다. (이 오토 스케일링을 기반으로 오버부킹을 어떻게 처리할 것인지 고민해보기)

<br>

### <u>phase 4</u>

- **운영자**
- **API 문서 (restdocs, swagger)**

<br>

### <u>phase 5</u>

- **readme 정리**
- **아키텍처 문서** → 인프라 구성도, CI/CD 등등
- **구현 요구사항 문서로 정리**
