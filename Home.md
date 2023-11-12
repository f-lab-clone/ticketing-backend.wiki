# 목차

1. Instruction
2. 팀원 소개
3. Issue List
4. Architecture

# 1. Instruction

프로젝트 진행 기간 : 2023.07.01 ~ 2023.11.12 ([회의록](https://github.com/f-lab-clone/ticketing-backend/wiki/%ED%9A%8C%EC%9D%98%EB%A1%9D))

![k6_with_grafana_demo](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/ce9a6833-b588-4f42-9b67-10f2b480f3a0)

> [TODO: 우리만의 이미지로 변경]


성능 테스트를 목적으로 티켓팅 서비스를 구현했습니다. 
- 기본적인 웹 아키텍처에 담을 수 있는 `Best Practice`에 대한 고민부터 대기열 설계까지 프로젝트에 적용했습니다. 
- `Terraform`과 `EKS`로 인프라 환경을 구축했으며 `Spring Boot`를 사용해 백엔드 환경을 구축. `Nodejs`와 `Redis`를 통해 대기열 시스템을 구축했습니다. 
- `K6`를 통해 몇가지 `Spike Test`를 진행했으며 `Prometheus`, `Grafana`를 통해 모니터링 후 개선사항을 보고서에 담았습니다.



| 이름 | Github | 기술 스택 |
| ---- | ---- | ---- |
| Backend    | https://github.com/f-lab-clone/ticketing-backend | kotlin, spring-boot, gradle, testcontainers, k6 | 
| Infra     | https://github.com/f-lab-clone/ticketing-infra | aws,eks,terraform,helm,grafana,prometheus |
| Queue System  | https://github.com/f-lab-clone/queuing-system | nodejs, redis|

# 2. 팀원 소개

| 이름 | 역할 | Github |
| ---- | ---- | ---- |
|  안준하    |   Project Leader / Infra  | [junha-ahn](https://github.com/junha-ahn) |
| 임하영     |  Infra     | [hihahayoung](https://github.com/hihahayoung) |
|  박정섭    |  Backend     | [ParkJeongseop](https://github.com/ParkJeongseop) |
|  김민준    |   Backend   | [minjun3021](https://github.com/minjun3021) |
> 하차자 제외 


[프로젝트 시작 일기](https://devkly.com/essay/f-lab-clone-start/)를 보면 알 수 있듯, 모두 **현역 군인**으로써 프로젝트를 진행했나갔습니다.




# 3. Issue List

성능테스트 보고서 

- [`SignIn` Spike Test 보고서](https://github.com/f-lab-clone/ticketing-backend/issues/105)
  - 100만건 데이터 단일 컬럼에 대한 인덱스 추가 후 Slow Query 개선
  - 암호화 CPU 성능 이슈: CPU 코어수 증가 및 [암호화 난이도 조절](https://github.com/f-lab-clone/ticketing-backend/issues/107)에 따른 변화 관찰

- [JVM Warm Up Test 보고서](https://github.com/f-lab-clone/ticketing-backend/issues/108)
  - 프로세스 생성 후 동일 테스트를 반복함으로 JVM CodeHeap 및 성능 변화 관찰

- [인터파크 트래픽 0.001% Spike Test 보고서](https://github.com/f-lab-clone/ticketing-backend/issues/135)
  - 천만건 데이터 `SELECT COUNT(*)`를 [`NoOffset` 구현](https://github.com/f-lab-clone/ticketing-backend/issues/113)으로 개선
  - 하나의 자원(=Event)에 대한 Lock 경쟁 발생에 대한 고민 및 [대기열 시스템](https://github.com/f-lab-clone/ticketing-backend/issues/72) 도입 후 테스트

- [인터파크 트래픽 0.01% Spike Test 보고서](https://github.com/f-lab-clone/ticketing-backend/issues/136)
  - Connection 쓰레드 생성에 따른 부하를 쓰레드 최소개수 단순 증가로 개선
  - DB Connection Pending을 Pool 개수 증가로 개선
  - [이벤트 페이지 조회 캐싱](https://github.com/f-lab-clone/ticketing-backend/issues/137)으로 개선



인프라
- 비용 절감을 위해 [AWS ALB 삭제 후 Nginx Ingress(Baremetal) 구축](https://github.com/f-lab-clone/ticketing-infra/issues/42)
- [How to scrape metrics from multiple pods using spring-actuator](https://medium.com/@hayounglim/prometheus-helm-how-to-scrape-metrics-from-multiple-pods-using-spring-actuator-08fccd0cf69e)
- [Terraform으로 EKS Pod에 Secret 주입](https://devkly.com/devops/terraform-secret-manager/)
- [[발표자료] Desired State를 중심으로 알아보는 인프라 환경](https://github.com/f-lab-clone/ticketing-backend/wiki/Desired-State%EB%A5%BC-%EC%A4%91%EC%8B%AC%EC%9C%BC%EB%A1%9C-%EC%82%B4%ED%8E%B4%EB%B3%B4%EB%8A%94-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%98%EA%B2%BD)

성능 테스트 환경 구축
- [Terraform을 통해 전체 배포 환경 구현](https://github.com/f-lab-clone/ticketing-infra/issues/1)
- [ALB LCU를 이용한 SpikeTest 요금 계산](https://github.com/f-lab-clone/ticketing-infra/issues/62)
- [성능테스트 환경 구축을 위한 고민](https://github.com/f-lab-clone/ticketing-infra/issues/32)
- [성능테스트 K6 스크립트 작성](https://github.com/f-lab-clone/ticketing-backend/issues/83)
- [테스트용 생성 및 대용량 데이터 DB Insert](https://github.com/f-lab-clone/ticketing-backend/issues/101) 
- [Prometheus, Grafana를 이용한 모니터링 환경 구축](https://github.com/f-lab-clone/ticketing-infra/issues/30)

백엔드
- [프로젝트 패키지 구조 고민](https://github.com/f-lab-clone/ticketing-backend/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%8C%A8%ED%82%A4%EC%A7%80-%EA%B5%AC%EC%A1%B0)
- [Convention Docs](https://github.com/f-lab-clone/ticketing-backend/wiki/Convention) (Branch, CommitMsg, Naming, HTTP Response, Serialization, Test 등 정의)
- Time 컨벤션, 레이어간 데이터(에러, 응답 등) 전달 형식, 로깅 등의 Best Practice 고민/구현을 담은 [API 고도화](https://github.com/f-lab-clone/ticketing-backend/issues/52)
- [jacoco + codecov를 이용한 테스트 커버리지 80% 이상 유지](https://github.com/f-lab-clone/ticketing-backend/issues/5)
- [testcontainer를 통해 MySQL Container 도입 통합테스트 환경 구축](https://github.com/f-lab-clone/ticketing-backend/issues/31)



# 4. Architecture

## Infra
 
![image](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/354a8f92-852c-4cd1-8713-de05e8aa83f0)

[Terraform을 통해 전체 배포 환경 구현](https://github.com/f-lab-clone/ticketing-infra/issues/1)

> NAT Gateway 비용 이슈로 [Public Subnet Node Group](https://github.com/f-lab-clone/ticketing-infra/issues/61#issuecomment-1748931936) 구성 사용

> ALB 비용 이슈로 인해 [ALB 삭제 후 Nginx Ingress(Baremetal) 구축](https://github.com/f-lab-clone/ticketing-infra/issues/42#issue-1878969608)

## CD Pipeline

![image](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/d8428a35-5262-4249-be35-1205a3686ea2)

## Performance Test 

[성능 테스트 환경 구축에 대한 고민](https://github.com/f-lab-clone/ticketing-infra/issues/32)
- 테스트 도구
- 성능테스트 자동화
- 성능테스트 부하발생 환경
- 테스트 결과 출력 및 분석 

[성능테스트 시나리오 상세 설명](https://github.com/f-lab-clone/ticketing-infra/wiki/Desired-State%EB%A5%BC-%EC%A4%91%EC%8B%AC%EC%9C%BC%EB%A1%9C-%EC%82%B4%ED%8E%B4%EB%B3%B4%EB%8A%94-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%98%EA%B2%BD#%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD%EC%9D%84-%EA%B5%AC%EC%84%B1%ED%96%88%EB%8A%94%EA%B0%80)
- 애플리케이션 데이터 초기화
- 성능 테스트 동시 실행


![result](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/5cc5b165-fdde-4b67-968f-b94dfc037cfd)

## 대기열 시스템

![image](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/cb32ad94-c810-446c-81a4-819a32f7c387)
[TODO: 사진 업데이트]

[대기열 시스템 설계 이슈](https://github.com/f-lab-clone/ticketing-backend/issues/72#issuecomment-1763249911)
- 갱신 누락, Non-blocking, 대기열 데이터 구조 등
