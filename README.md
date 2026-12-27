<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="RFID 위치 추정. 신호 세기를 비교해 태그의 위치 어림. Java · KNN · GNN" width="100%">
</picture>

# RFID 신호로 위치 추정하기

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

위치를 아는 태그(기준)와 모르는 태그(대상)의 **신호 세기(RSSI)를 비교해** 대상이 어디 있는지 어림하는 콘솔 프로그램입니다. 2018년에 만들었습니다.

```mermaid
flowchart LR
    A[RFID_Data.txt 태그 인식 기록] --> B[태그마다 신호의 평균과 편차 계산]
    B --> C[대상과 신호가 비슷한 기준 태그 고르기]
    C --> D[비슷할수록 큰 가중치로 좌표 평균]
```

## 두 가지 방법

| 방법 | 기준 태그를 고르는 방법 |
|---|---|
| KNN | 신호 세기가 가까운 K개 |
| GNN | 신호가 비슷한 태그 하나를 정하고 그 주변의 태그를 묶음 |

## 실행
`RFID_Data.txt`가 있는 폴더에서 실행합니다.

```bash
javac -encoding MS949 -d out RFIDTag/*.java
java -cp out Main
```

| 메뉴 | 하는 일 |
|---|---|
| A | 기준 태그 분석 |
| B | 대상 태그 분석 |
| C | KNN으로 위치 추정 (K 입력) |
| D | GNN으로 위치 추정 (개수 입력) |
| E | 종료 |

## 알아 둘 점
- 대상 태그의 번호와 기준 태그의 좌표는 `Main.java`에 적혀 있습니다.
- **계산 오류가 있습니다.** 대상 하나를 계산할 때마다 기준 태그의 좌표가 바뀌어 두 번째 대상부터 결과가 틀어질 수 있고, 신호 평균에도 이전 평균이 섞입니다. 다시 실행해도 해결되지 않습니다.
- 좌표가 (0, 0)으로 나오는 태그가 있습니다. 실제 위치와 비교한 정확도는 아직 재지 않았습니다.
