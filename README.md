# 📡 Wi-Fang!

**도면과 스마트폰 측정값으로 공유기 설치 위치를 추천하는 서비스**

중앙대학교 소프트웨어학부 캡스톤디자인<br>
🏆 2026 CAU 공학학술제 소프트웨어대학장상 수상

<p align="center">
  <img src="docs/images/main.png" width="90%" alt="도면 위에 공유기를 놓고 예상 신호를 확인하는 화면">
</p>

<br>

## 💡 개발 배경

Wi-Fi 신호가 약할 때, 공유기를 **추가해야 하는지** 아니면 **위치만 옮기면 되는지** 판단하기는 쉽지 않습니다.<br>
Wi-Fang!은 공유기를 설치하거나 옮기기 전에 그 효과를 미리 확인할 수 있도록 돕습니다.

| 기존 방식 | Wi-Fang! |
|---|---|
| 경험에 의존해 설치하고, 문제가 생기면 재배치 | 설치 **전에** 위치별 효과를 비교 |
| 비용이 높고 전문 지식이 필요한 설계 도구 | **도면과 스마트폰**만으로 이용 |
| 현재 신호만 보여주는 측정 앱 | **적합한 설치 위치**까지 추천 |

<br>

## 🧭 사용 흐름

| 1. 도면 등록 | 2. 신호 예측 | 3. 현장 측정 | 4. 위치 추천 |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/step1-editor.png" width="172" alt="인식된 도면"> | <img src="docs/images/step2-simulation.png" width="172" alt="예상 신호 지도"> | <img src="docs/images/step3-measurement.png" width="172" alt="측정 경로와 보정된 신호 지도"> | <img src="docs/images/step4-recommendation.png" width="172" alt="추천된 공유기 위치"> |
| 벽·문·창문을<br>자동으로 인식 | 공유기 배치에 따른<br>신호 범위 확인 | 스마트폰 측정값으로<br>예측 결과 보정 | 적합한 설치 위치를<br>순위로 제시 |

2·3번 그림에서 빨간색은 강한 신호, 파란색은 약한 신호를 나타냅니다.

<details>
<summary><b>단계별 상세 설명</b></summary>

<br>

| 단계 | 처리 과정 | 결과 |
|:---:|---|:---:|
| **1. 도면 등록** | ① U-Net으로 벽, YOLO로 문·창문·가구 인식<br>② 직선 검출 결과와 비교해 실제 벽만 선별<br>③ OCR로 치수를 읽어 미터 단위로 변환 | **실제 크기의<br>공간 모델** |
| **2. 신호 예측** | ① 벽 재질, 공유기 높이, 주파수(2.4/5GHz) 반영<br>② Sionna RT로 전파 경로 계산 | **예상<br>신호 지도** |
| **3. 현장 측정** | ① ARCore로 위치를 추정하며 신호 세기(RSSI) 기록<br>② 선형 변환으로 전체적인 차이 보정<br>③ IDW·GPR 보간으로 지점별 오차 보정 | **보정된<br>신호 지도** |
| **4. 위치 추천** | ① 거리와 벽 감쇠 기반 모델로 모든 후보 채점<br>② 커버리지와 약한 구역 개선을 우선 평가<br>③ 선택한 후보를 Sionna RT로 정밀 검증 | **추천 위치<br>순위** |

U-Net과 YOLO는 공개 도면 데이터셋(CubiCasa5K)으로 학습했습니다.

</details>

<br>

## 📊 결과

<table>
  <tr>
    <th width="280">예측 오차(MAE)</th>
    <th width="280">신호 커버리지</th>
    <th width="280">하위 10% 지점 신호</th>
  </tr>
  <tr>
    <td align="center"><h3>61% 감소</h3>18.68 → <b>7.29 dB</b></td>
    <td align="center"><h3>22.6%p 증가</h3>50.3 → <b>72.9%</b></td>
    <td align="center"><h3>11.8 dB 개선</h3>-73.3 → <b>-61.5 dBm</b></td>
  </tr>
  <tr>
    <td align="center">측정값 반영 전 → 후</td>
    <td align="center">현재 위치 → 추천 위치</td>
    <td align="center">현재 위치 → 추천 위치</td>
  </tr>
</table>

- **예측 오차(MAE)**: 예측값과 실제 측정값의 평균 차이로, 보정에 사용하지 않은 지점에서 계산했습니다.
- **신호 커버리지**: 신호 세기가 기준값 이상인 지점의 비율입니다.
- **하위 10% 지점 신호**: 전체 지점의 90%가 이 값 이상의 신호를 받습니다. 0에 가까울수록 강한 신호입니다.

스터디룸 한 층에서 실험한 결과이며, 추천 위치의 값은 시뮬레이션으로 계산했습니다.

<br>

## 🔧 핵심 기술

| 과제 | 해결 방법 | 기술 |
|---|---|---|
| 도면에 벽이 아닌 선이 섞여 있음 | AI가 인식한 벽과 겹치는 선만 선별 | U-Net, YOLO, OCR |
| 설치 전에는 신호를 확인할 수 없음 | 전파가 벽을 통과하고 반사되는 경로를 계산 | Sionna RT |
| 예측과 실제 신호에 차이가 있음 | 현장에서 측정한 신호로 예측을 보정 | ARCore, IDW, GPR |
| 모든 위치를 정밀 계산하면 오래 걸림 | 간단한 계산으로 후보를 줄인 뒤 정밀 검증 | Path-loss, Sionna RT |

<br>

## 🏗️ 시스템 구조

```mermaid
flowchart LR
    Web["웹<br/>React"] -->|작업 요청| API["백엔드<br/>FastAPI"]
    App["측정 앱<br/>Android"] -->|위치 + 신호 세기| API
    API --> DB[("PostgreSQL<br/>+ PostGIS")]
    subgraph GPU["AI 서버 (GPU)"]
        AI["도면 인식<br/>U-Net · YOLO"]
        RF["신호 예측<br/>Sionna RT"]
    end
    API -->|계산 요청| GPU
    GPU -->|결과 저장| S3[("AWS S3")]
    API -.->|완료 여부 확인| S3
```

- **AI 서버 분리**: 도면 인식과 신호 예측에는 GPU가 필요하므로, 웹 요청을 처리하는 백엔드와 서버를 나누었습니다.
- **비동기 처리**: 계산이 끝날 때까지 기다리면 요청 하나가 5~15분 동안 멈출 수 있습니다. 따라서 요청을 작업으로 등록해 바로 응답하고, 백엔드가 결과 저장 여부를 주기적으로 확인해 상태를 갱신합니다.

<br>

## 🛠️ 기술 스택

| 영역 | 기술 |
|---|---|
| **프론트엔드** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) ![Konva](https://img.shields.io/badge/Konva-0D83CD?style=flat-square&logo=konva&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **백엔드** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square) ![Alembic](https://img.shields.io/badge/Alembic-6B7280?style=flat-square) |
| **AI, 전파 예측** | ![U-Net](https://img.shields.io/badge/U--Net-6B7280?style=flat-square) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![EasyOCR](https://img.shields.io/badge/EasyOCR-6B7280?style=flat-square) ![Sionna RT](https://img.shields.io/badge/Sionna%20RT-76B900?style=flat-square&logo=nvidia&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) |
| **모바일** | ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white) ![ARCore](https://img.shields.io/badge/ARCore-34A853?style=flat-square) |
| **인프라** | ![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square) ![AWS SageMaker](https://img.shields.io/badge/AWS%20SageMaker-01A88D?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

<br>

## 📁 레포지토리

| 레포 | 내용 |
|---|---|
| **wifi_web-platform** (현재) | 웹 프론트엔드, 백엔드 |
| [wifi-ai_service](https://github.com/capstone2-08-05/wifi-ai_service) | 도면 인식 AI, 전파 예측 서버 |
| [wifi_mobile](https://github.com/capstone2-08-05/wifi_mobile) | 신호 측정용 Android 앱 |

설치와 실행 방법은 [실행 가이드](SETUP.md)에 있습니다.
