# 목차

# 1. Instruction

프로젝트 진행 기간 : 2023.07.01 ~ 2023.11.12 (약 5개월)

[TODO: K6 => Grafana 영상 첨부 위치]

성능 테스트를 목적으로 티켓팅 서비스를 구현했습니다. 기본적인 웹 아키텍처에 담을 수 있는 고민부터 대기열 설계까지 프로젝트에 적용해보았습니다.

# 2. 팀원 소개


| 이름 | 역할 | Github |
| ---- | ---- | ---- |
|  안준하    |   Project Leader / Infra  | [junha-ahn](https://github.com/junha-ahn) |
| 임하영     |  Infra     | [hihahayoung](https://github.com/hihahayoung) |
|  박정섭    |  Backend     | [ParkJeongseop](https://github.com/ParkJeongseop) |
|  김민준    |   Backend   | [minjun3021](https://github.com/minjun3021) |
> 하차자 제외

[프로젝트 시작 일기](https://devkly.com/essay/f-lab-clone-start/)를 보면 알 수 있듯, 모두 **현역 군인**으로써 프로젝트를 진행했나갔습니다.

# 3. Architecture

## Infra
 
![image](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/354a8f92-852c-4cd1-8713-de05e8aa83f0)

[Terraform을 통해 전체 배포 환경 구현](https://github.com/f-lab-clone/ticketing-infra/issues/1)

> NAT Gateway 비용 이슈로 [Public Subnet Node Group](https://github.com/f-lab-clone/ticketing-infra/issues/61#issuecomment-1748931936) 구성 사용

> ALB 비용 이슈로 인해 [ALB 삭제 후 Nginx Ingress(Baremetal) 구축](https://github.com/f-lab-clone/ticketing-infra/issues/42#issue-1878969608)

## CD Pipeline

![image](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/d8428a35-5262-4249-be35-1205a3686ea2)

## Performance Test 


성능 테스트 환경 구축에 대한 고민은 [링크](https://github.com/f-lab-clone/ticketing-infra/issues/32)를 참고해주세요.
- 테스트 도구
- 성능테스트 자동화
- 성능테스트 부하발생 환경
- 테스트 결과 출력 및 분석 

아래와 같은 시나리오에 대한 이유는 [링크](https://github.com/f-lab-clone/ticketing-infra/wiki/Desired-State%EB%A5%BC-%EC%A4%91%EC%8B%AC%EC%9C%BC%EB%A1%9C-%EC%82%B4%ED%8E%B4%EB%B3%B4%EB%8A%94-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%98%EA%B2%BD#%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD%EC%9D%84-%EA%B5%AC%EC%84%B1%ED%96%88%EB%8A%94%EA%B0%80)를 참고해주세요.
- 애플리케이션 데이터 초기화
- 성능 테스트 동시 실행


![result](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/5cc5b165-fdde-4b67-968f-b94dfc037cfd)

## 대기열 시스템

![image](https://github.com/f-lab-clone/ticketing-backend/assets/41976906/cb32ad94-c810-446c-81a4-819a32f7c387)
[TODO: 사진 업데이트]

[대기열 시스템 설계 이슈](https://github.com/f-lab-clone/ticketing-backend/issues/72#issuecomment-1763249911)
- 갱신 누락, Non-blocking, 대기열 데이터 구조 등


# 4. 






