# Distributed Lock Burst Benchmark

> 서울신학대학교(STU) 일반대학원 IT융합학과 석사학위논문(2026)
> *Design of an Adaptive Framework Based on Performance Analysis of Distributed Lock Mechanisms in Distributed WAS Environments*

본 프로젝트는 **수강신청(Enrollment)** 시스템을 모사하여, 특정 시점에 요청이 폭증하는 **버스트 트래픽(Burst Traffic)** 상황에서 각 분산 락 메커니즘이 시스템의 정합성과 가용성을 얼마나
안정적으로 방어하는지 연구합니다.

> [!NOTE]
> 석사 논문 시점의 코드와 실험 데이터는 [`thesis-final`](https://github.com/HKoiKoi/concurrency-control-benchmarks/tree/thesis-final) 태그에서 볼 수 있습니다. `main`은 논문 이후 개선 중인 버전입니다.

## 한눈에 보기

- **문제:** 다중 WAS 환경에서 수강신청처럼 요청이 한꺼번에 몰리면 갱신 손실과 정원 초과가 발생할 수 있습니다.
- **비교:** 비관적 락, Redis Spin 락, Redis Pub/Sub 락, ZooKeeper 락을 Vuser 500·800·1000에서 36회씩 측정했습니다.
- **제안:** 부하에 따라 비관적 락과 Pub/Sub 락을 전환하는 **적응형 분산 락 프레임워크(ADLF)**
- **결과:** Vuser 1000에서 ADLF의 평균 TPS는 84.90으로, 가장 높은 Pub/Sub 락(87.75)에 근접했고 p95 지연 시간은 1.8% 높았습니다.

**목차:** [아키텍처](#시스템-아키텍처) · [비교 대상](#비교-분석-대상) · [적응형 락](#적응형-락-adlf) · [테스트 시나리오](#테스트-시나리오-burst-traffic) · [결과](#결과) · [결론](#결론) · [실행 방법](#실행-방법) · [알려진 한계](#알려진-한계)

---

## 시스템 아키텍처

![데이터베이스(MySQL) 중심의 동시성 제어 아키텍처](/docs/images/readme/database-level-concurrency-control-architecture.png)

> **그림 1:** 데이터베이스(MySQL) 중심의 동시성 제어 아키텍처. `No Lock`과 `Pessimistic Lock` 전략이 구현되어 있습니다.

![Redis 기반의 동시성 제어 아키텍처](/docs/images/readme/redis-based-distributed-locking-architecture.png)

> **그림 2:** Redis 기반의 동시성 제어 아키텍처. `Spin Lock`(`Lettuce`)과 `Pub/Sub Lock`(`Redisson`) 전략이 구현되어 있습니다.

![ZooKeeper 기반의 동시성 제어 아키텍처](/docs/images/readme/zookeeper-based-distributed-coordination-architecture.png)

> **그림 3:** ZooKeeper 기반의 분산 코디네이터 아키텍처. `ZooKeeper Lock`(`Curator`) 전략이 구현되어 있습니다.

- **Load Tester:** nGrinder
- **Load Balancer:** Nginx (HTTP 리버스 프록시, WAS 2대에 라운드 로빈 분산)
- **Application Server:** Spring Boot (Java) × 2
- **Database:** MySQL
- **Distributed Lock Managers:**
  - **Redis:** Lettuce(Spin Lock), Redisson(Pub/Sub Lock)
  - **ZooKeeper:** Apache Curator

---

## 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| Language / Framework | Java 21, Spring Boot 3.5.11, Spring Data JPA |
| Database | MySQL 8.0 |
| Distributed Lock | Redis 7.2 (Lettuce, Redisson 3.27.2), ZooKeeper 3.9 (Curator 5.6.0) |
| Infra | Docker Compose, Nginx |
| Test | nGrinder 3.5.9-p1, JUnit 5, Testcontainers |
| Analysis | Python (pandas, NumPy, Matplotlib) |

---

## 데이터 모델링 (ERD)

본 프로젝트에서의 테스트 시나리오는 수강신청 시스템입니다.
수강신청 시나리오를 바탕으로 동시성 이슈를 재현하며 이를 해결하기 위한 다양한 전략을 분석합니다.

수강신청 시나리오는 다음과 같은 핵심 도메인으로 구성됩니다.

- **COURSE:** 강의 정보를 담는 엔터티로, 동시성 제어의 핵심 타겟(공유 자원)이 됩니다.
- **STUDENT:** 학생 정보를 담는 엔터티로, 부하 테스트를 위한 사용자 더미 데이터입니다.
- **ENROLLMENT:** 수강신청 정보를 담는 엔터티로, `COURSE`와 `STUDENT`의 매핑 테이블입니다. (중복 신청 방지를 위한 Unique Constraint(`student_id`,
  `course_id`) 적용)

![Enrollment ERD](/docs/images/readme/enrollment-erd.png)

---

## 비교 분석 대상

| 방식                      | 구현 도구                   | API (`POST /v1/enrollments/...`) | 비고                      |
| :------------------------ | :-------------------------- | :------------------------------- | :------------------------ |
| **No Lock**               | MySQL (JPA)                 | `no-lock`                        | 기준선 (부하 테스트 제외) |
| **Pessimistic Lock**      | MySQL (`SELECT FOR UPDATE`) | `pessimistic-lock`               |                           |
| **Spin Lock**             | Redis (Lettuce)             | `spin-lock`                      |                           |
| **Pub/Sub Lock**          | Redis (Redisson)            | `pub-sub-lock`                   |                           |
| **ZooKeeper Lock**        | ZooKeeper (Curator)         | `zookeeper-lock`                 |                           |
| **Adaptive Lock (ADLF)**  | Pessimistic ↔ Redisson      | `adaptive-lock`                  | 부하에 따라 전략 전환     |

---

## 적응형 락 (ADLF)

실시간 부하에 따라 **비관적 락**과 **Redisson Pub/Sub 락**을 전환합니다.

```text
요청 → AdaptiveLockAspect (@AdaptiveLock)
         ├─ TpsMetricService      : 1초 주기 TPS 측정, 지수 이동 평균(α = 0.5)
         ├─ AdaptiveLockManager   : 이용률 ρ = TPS / μ 로 전략 결정
         └─ LockStrategyFactory   : 선택된 DistributedLock 구현체 반환
```

| 현재 전략 | 전환 조건 | 다음 전략 |
| :-------- | :-------- | :-------- |
| Pessimistic | ρ ≥ 0.24 | Redisson |
| Redisson | ρ < 0.22 | Pessimistic |

- μ(처리 한계)는 `223.89 req/s`로, 부하 테스트에서 관측한 Peak TPS 평균 중 가장 높은 값입니다.
- 상향(0.24)과 하향(0.22) 임계점을 다르게 두어, 경계 부근에서 전략이 반복해서 바뀌는 것을 막습니다(히스테리시스).

---

## 테스트 시나리오: Burst Traffic

본 연구는 일반적인 요청 유입이 아닌, 수강신청 오픈 직후 발생하는 **폭발적인 트래픽** 상황을 가정합니다.

### 1. 트래픽 모델링

- **Target:** 수강신청 API (정원 200명인 강의 1개)
- **Vuser 단계:** WAS 2대의 Tomcat 스레드 합계(400)를 기준으로 설정
  - 500명(임계 부하), 800명(과부하), 1000명(포화 부하)
- **도착 패턴:** 포아송 과정과 지수 감쇠 모델 기반. 스크립트에서는 10초 구간의 절단 지수 분포(λ = 1)로 도착 시점을 정해, 요청 대부분이 시작 직후에 몰립니다.
- **측정 주기:** Vuser 200명 웜업 → 3분 안정화 → 본 측정 → 7분 휴지
- **반복:** 조합(락 × Vuser)마다 36회 (중심극한정리 기준 n ≥ 30)
- **환경:** 10코어 CPU의 단일 Docker 호스트, WAS 컨테이너당 CPU 2코어, Tomcat 최대 스레드 200

### 2. 측정 지표

| 지표 | 정의 | 분석적 의미 |
| :--- | :--- | :---------- |
| **Mean TPS** | nGrinder의 구간별 TPS 평균. 정원 초과로 거절된 요청(409)도 포함 | 처리 용량 |
| **Mean Latency ($\mu$)** | 요청 수 가중 평균 응답 시간 | 일반적인 체감 속도 |
| **Std Dev ($\sigma$)** | 구간 내 분산과 구간 간 분산을 합친 표준편차 | 응답 시간의 변동성 |
| **$2\sigma$** | 표준편차의 2배 | 응답 시간 분포의 폭 |
| **p95 Latency** | 로그 정규 분포를 가정해 평균과 분산에서 추정한 값 | Long-tail 분석 |

계산식은 [`analysis/analysis-method.md`](analysis/analysis-method.md)에 있습니다.

---

## 결과

값은 36회 측정의 요약이며, 원본은 [`data/results`](data/results)에 있습니다.

### 정합성

기록된 540회 측정 모두에서 수강신청 이력과 강의의 수강 인원이 **정원 200명과 일치**했습니다. ([`data/results/consistency`](data/results/consistency))

### Overall Mean TPS (req/s)

| 방식 | 500 | 800 | 1000 |
| :--- | ---: | ---: | ---: |
| Pessimistic Lock | **53.46** | 74.21 | 84.21 |
| Spin Lock | 51.50 | 71.05 | 80.13 |
| Pub/Sub Lock | 52.19 | **77.17** | **87.75** |
| ZooKeeper Lock | 51.14 | 72.81 | 76.54 |
| Adaptive Lock | 49.67 | 69.39 | 84.90 |

### Mean Peak TPS (req/s)

| 방식 | 500 | 800 | 1000 |
| :--- | ---: | ---: | ---: |
| Pessimistic Lock | 138.40 | 187.14 | 222.61 |
| Spin Lock | 141.21 | 190.17 | 220.26 |
| Pub/Sub Lock | **150.11** | **203.99** | **223.89** |
| ZooKeeper Lock | 133.82 | 190.43 | 206.17 |
| Adaptive Lock | 135.42 | 186.85 | 205.12 |

### Overall Mean Latency (ms)

| 방식 | 500 | 800 | 1000 |
| :--- | ---: | ---: | ---: |
| Pessimistic Lock | 310.66 | 563.11 | **660.91** |
| Spin Lock | 326.48 | **506.29** | 708.40 |
| Pub/Sub Lock | **281.46** | 585.05 | 687.44 |
| ZooKeeper Lock | 303.99 | 529.59 | 697.99 |
| Adaptive Lock | 318.69 | 587.05 | 703.39 |

### p95 Latency (ms, 추정값)

| 방식 | 500 | 800 | 1000 |
| :--- | ---: | ---: | ---: |
| Pessimistic Lock | 857.87 | 1371.57 | **1568.47** |
| Spin Lock | 905.36 | **1302.00** | 1687.46 |
| Pub/Sub Lock | **791.79** | 1452.86 | 1629.41 |
| ZooKeeper Lock | 844.17 | 1337.55 | 1632.82 |
| Adaptive Lock | 863.27 | 1455.10 | 1658.79 |

### $2\sigma$ (ms)

| 방식 | 500 | 800 | 1000 |
| :--- | ---: | ---: | ---: |
| Pessimistic Lock | 696.15 | **943.43** | **1048.07** |
| Spin Lock | 717.05 | 955.60 | 1125.12 |
| Pub/Sub Lock | **659.86** | 1015.75 | 1070.65 |
| ZooKeeper Lock | 696.70 | 971.28 | 1051.93 |
| Adaptive Lock | 725.74 | 1017.13 | 1087.37 |

### 그래프

![Overall Mean TPS 비교](data/figures/tps_mean_comparison.png)

![p95 Latency 비교](data/figures/latency_p95_comparison.png)

![2-Sigma 안정성 비교](data/figures/stability_comparison.png)

<details>
<summary>Pessimistic vs Pub/Sub vs Adaptive 3자 비교 그래프</summary>

![Mean TPS 3자 비교](data/figures/tps_mean_3way_comparison.png)

![p95 Latency 3자 비교](data/figures/latency_p95_3way_comparison.png)

![2-Sigma 3자 비교](data/figures/stability_2sigma_3way_comparison.png)

</details>

---

## 결론

논문의 결론을 요약한 것입니다.

1. **모든 부하 구간에서 가장 좋은 단일 락은 없었습니다.**
   - Vuser 500에서는 외부 통신이 없는 비관적 락의 평균 TPS가 가장 높았습니다(53.46).
   - Vuser 800과 1000에서는 Pub/Sub 락이 가장 높았습니다(77.17, 87.75).
   - Vuser 1000의 p95와 $2\sigma$는 비관적 락이 가장 낮았습니다.
2. **ADLF는 부하에 따라 두 전략을 전환합니다.** EWMA로 평활한 TPS와 히스테리시스(0.24 / 0.22)를 사용해 잦은 전환을 억제합니다.
3. **전환에는 비용이 있습니다.** ADLF의 평균 TPS는 각 구간에서 가장 높은 단일 락보다 약 3~10% 낮았습니다.

---

## 실행 방법

필요한 도구: Docker, Docker Compose (테스트에는 JDK 21, 부하 테스트와 분석에는 Python 3)

### 1. 환경 실행

```bash
cp .env.sample .env
docker compose up -d --build
```

Nginx(`localhost:8080`), WAS 2대, MySQL, Redis, ZooKeeper, nGrinder(`localhost:80`)가 실행됩니다. 강의 1개와 학생 1,200명은 자동으로 생성됩니다.

```bash
curl -X POST http://localhost:8080/v1/enrollments/pessimistic-lock \
  -H "Content-Type: application/json" \
  -d '{"studentId": 1, "courseId": 1}'
```

### 2. 테스트

```bash
./gradlew test   # Testcontainers를 사용하므로 Docker가 필요합니다
```

### 3. 부하 테스트

1. [`docs/scripts/ngrinder`](docs/scripts/ngrinder)의 스크립트를 nGrinder Controller에 등록하고 성능 테스트를 만듭니다.
2. 실행 스크립트의 `IDS` 값을 생성한 성능 테스트 ID에 맞춥니다.
3. 레포지토리 루트에서 실행합니다.

```bash
pip install requests python-dotenv
python scripts/performance/ngrinder_suite.py            # 락 4종
python scripts/performance/ngrinder_adaptive_suite.py   # Adaptive Lock
```

### 4. 분석

> [!WARNING]
> 아래 명령은 커밋된 `data/`의 결과와 그래프를 덮어씁니다.

```bash
pip install pandas numpy matplotlib
cd analysis
python preprocess_ngrinder.py
python analysis_tps.py
python analysis_latency.py
for f in plot_*.py; do python "$f"; done
```

---

## 디렉터리 구조

```text
├── src/                  # Spring Boot 애플리케이션과 테스트
├── analysis/             # 전처리, 통계 분석, 그래프 스크립트
├── data/
│   ├── raw/              # nGrinder 원본 CSV
│   ├── processed/        # 병합 데이터
│   ├── results/          # 요약 통계, 정합성 로그, 요청 유입량
│   └── figures/          # 그래프
├── docs/scripts/ngrinder # nGrinder 부하 스크립트
├── scripts/performance/  # 부하 테스트 자동화
├── infra/nginx/          # Nginx 설정
└── init/                 # DB 스키마
```

---

## 알려진 한계

논문 이후 코드를 다시 검토하며 확인한 사항입니다. 논문 시점의 코드와 수치는 `thesis-final` 태그에 그대로 보존합니다.

**구현**

- **적응형 락 전환 구간:** Redisson 경로는 DB 락 없이 강의를 조회하므로, 비관적 락 경로와 상호 배제되지 않습니다. 전략이 섞이면 갱신 유실이 생길 수 있습니다. 기록된 측정의 정합성 로그에서는 발생하지 않았습니다.
- **락 자동 만료:** Pub/Sub 락과 Spin 락은 만료 시간을 3초로 고정합니다. Redisson의 watchdog은 동작하지 않으며, 트랜잭션이 3초를 넘으면 락이 먼저 풀립니다.
- **리셋 API:** `POST /v1/benchmarks/reset`은 락 키뿐 아니라 **Redis의 모든 키를 삭제**합니다.

**실험 설계**

- 락 대기 시간이 서로 다릅니다. (Spin 3초, Redisson·ZooKeeper 5초, 비관적 락은 MySQL 설정)
- TPS와 응답 시간에는 정원 초과로 거절된 요청이 포함됩니다.
- μ는 전체 시스템 기준인데, 적응형 락의 TPS는 WAS 한 대 기준으로 측정합니다.
- Adaptive Lock(2026-05-06 ~ 05-08)은 나머지 4종(2026-04-12 ~ 04-18)과 다른 시기에 측정했습니다.

**분석**

- p95는 실측값이 아닌 추정값입니다.
- `analysis_latency.py`의 Z값이 `1.63385`로, 분석 문서의 `1.64485`와 다릅니다. 표의 p95는 `1.64485` 기준보다 약 8~13ms(1% 미만) 낮으며, 락 간 순위는 같습니다.
- 논문 Table 4-2의 p95 중 5개 값(Pub/Sub 800·1000, ZooKeeper 500·800·1000)은 `1.64485`로 계산된 값입니다. 그래서 같은 논문의 Figure 4-3, Table 6-2 및 위 표와 다릅니다.

## 향후 계획

- [ ] 갱신 유실 재현 테스트 작성 및 수정
- [ ] 리셋 API의 키 삭제 범위 수정
- [ ] 락 대기 시간을 통일하고, 성공과 거절을 분리해 재측정
- [ ] p95 실측 도입
- [ ] GitHub Actions CI 구성

논문에서 제시한 후속 연구는 다음과 같습니다.

- [ ] CPU, 메모리, 커넥션 풀, 네트워크 지연을 함께 보는 전환 기준
- [ ] 머신러닝·강화학습을 이용한 임계점 자동 조정
- [ ] 분산 세마포어 등 전환 대상 전략 확대
- [ ] 더 큰 트래픽과 클러스터 환경에서 검증
