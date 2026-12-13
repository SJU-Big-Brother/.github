<div align="center">

<img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/screen-control.jpg" alt="빅브라더 관제 화면. 사건이 확정되면 해당 카메라가 가장 크게 보인다" width="100%">

# Big Brother

**CCTV 관제원을 위한 다중 CCTV 위험상황 탐지 및 통합 관제**

CCTV 위험 사건을 AI가 고르고, 근거와 함께 알려 준다.

![사건 재현율 96.7%](https://img.shields.io/badge/사건_재현율-96.7%25-B45309?style=for-the-badge)
![정밀도 87.9%](https://img.shields.io/badge/정밀도-87.9%25-B45309?style=for-the-badge)
![시간당 오경보 1.56건](https://img.shields.io/badge/시간당_오경보-1.56건-1E2A4A?style=for-the-badge)
![경보 확정 3.14초](https://img.shields.io/badge/경보_확정-3.14초-1E2A4A?style=for-the-badge)

세종대학교 컴퓨터공학과 캡스톤디자인 2분반 1조 · 2026-2학기 창의설계경진대회

</div>

## 배경

관제요원 한 사람이 맡는 CCTV는 2022년 379대에서 2024년 477대로 늘었다([머니투데이, 2025.03](https://www.mt.co.kr/society/2025/03/10/2025030711595172247)). 광진구 CCTV 통합관제센터 현직 관제원 설문에서는 응답자 대부분이 AI 오탐을 문제로 꼽았다.

> "오탐이 비중을 많이 차지 … 나중엔 그 부분에 무감각해짐"

경보에 근거가 없으면 관제원은 영상을 처음부터 다시 확인해야 한다. 빅브라더는 오경보를 줄이고, 경보마다 근거를 붙인다.

## 주요 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/f1-live-commentary.gif" alt="실시간 상황 해설 시연" width="100%">
      <b>1. 실시간 상황 해설</b><br>
      카메라 9대 가운데 사건 카메라를 가장 크게 보여 주고, AI가 달라진 장면을 한 줄씩 해설한다.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/f2-multiview.gif" alt="다중 시점 판정 시연" width="100%">
      <b>2. 다중 시점 판정</b><br>
      시점마다 위험도를 재고, 기준을 넘으면 감지에서 확정으로 넘어간다. 여러 카메라의 경보는 현장 사건 하나로 합친다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/f3-report.gif" alt="보고서 자동 작성 시연" width="100%">
      <b>3. 보고서 자동 작성</b><br>
      일시·장소·유형은 기록에서 채우고 사건 내용은 AI가 쓴다. 관제원은 검수만 한다.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/f4-judgment.gif" alt="관제원 판정 시연" width="100%">
      <b>4. 관제원 판정</b><br>
      사건이 맞는지, 아니라면 왜 아닌지를 남긴다. 판정은 재학습 데이터로 쌓인다.
    </td>
  </tr>
</table>

## 성과

시험용 30사건을 2026년 11월 9일에 측정했다. 비교 기준은 공개 VLM(Gemma 4 26B-A4B)에 영상만 넣어 위험 여부를 묻는 방식이다.

| 지표 | 공개 VLM 단독 | 빅브라더 |
|---|---|---|
| 사건 재현율 | 63.3% (19/30) | **96.7% (29/30)** |
| 정밀도 | 25.0% | **87.9%** |
| 시간당 오경보 | 22.18건 | **1.56건** (93% 감소) |

- 같은 장소를 찍는 카메라별 경보 172건이 현장 경보 80건으로 줄었다(개발용 실행).
- 사건 시작부터 경보 확정까지 중앙값 3.14초, 사건 설명 생성은 95%가 12.75초 안에 끝난다.
- 평가 영상은 AI Hub 다각도 CCTV 생활안전 데이터의 연출 영상이다.

## 시스템 구조

<img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/architecture.png" alt="시스템 구조와 AI 파이프라인" width="100%">

카메라마다 사람의 관절을 뽑아 행동을 판별하고, 여러 시점의 결과를 현장 사건 하나로 합친다. VLM은 확정된 사건만 설명한다. 서버는 사건과 근거 사진을 저장하고, 관제 화면은 경보·사건 설명·실시간 해설·보고서를 보여 준다.

## 저장소

| 저장소 | 역할 | 기술 |
|---|---|---|
| [Big-Brother-FE](https://github.com/SJU-Big-Brother/Big-Brother-FE) | 관제 화면 | React 19 · TypeScript · Vite |
| [Big-Brother-BE](https://github.com/SJU-Big-Brother/Big-Brother-BE) | 서버·저장 | Spring Boot 4.1 · Java 21 · PostgreSQL · Amazon S3 |
| [Big-Brother-vlm](https://github.com/SJU-Big-Brother/Big-Brother-vlm) | AI 분석 서버 | YOLO-Pose · ST-GCN++ · Gemma 4 |

## 포스터

<div align="center">
<img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/poster.jpg" alt="2026-2학기 창의설계경진대회 포스터" width="560">
</div>

## 수상

<div align="center">
<img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/award-team.jpg" alt="창의설계경진대회 대상 수상 후 팀 사진" height="400">
<img src="https://raw.githubusercontent.com/SJU-Big-Brother/.github/main/profile/assets/award-certificates.jpg" alt="창의설계경진대회 대상 상장" height="400">
</div>

2026년 제22회 세종대학교 창의설계경진대회 **대상** (2026년 12월 11일)

## 팀

| 백지훈 | 홍의민 | 김재현 | 서현진 |
|:---:|:---:|:---:|:---:|
| BE | FE | AI | AI |
| [@Chuseok22](https://github.com/Chuseok22) | [@EM-H20](https://github.com/EM-H20) | [@kjh0718](https://github.com/kjh0718) | [@nonactress](https://github.com/nonactress) |
