# NASA 케플러 데이터로 진짜 외계행성 찾기

25012342_최규빈_기계학습실습 기말 개별 프로젝트

케플러 우주망원경이 찾은 외계행성 후보(KOI) 중 **진짜 행성(CONFIRMED)과 가짜 신호(FALSE POSITIVE)를 구분하는 이진 분류 모델**을 만들고
아직 판정되지 않은 후보(CANDIDATE)에 점수를 매겨 **추가 관측 우선순위(진짜일 가능성 TOP 10)**를 제안합니다.

- 데이터: NASA Exoplanet Archive, Kepler Objects of Interest (cumulative) 표

## 폴더 구조

```
.
├── README.md
├── exoplanet_classification.ipynb   # 전체 코드 (Colab 기준)
└── data/
    └── kepler_koi.csv               # 데이터 (약 9,500행)
```

## 실행 방법 (Google Colab 기준)

1. 아래 링크로 노트북을 Colab에서 엽니다.
   `https://colab.research.google.com/github/kyubin06/ml-final-project/blob/main/25012342_%EC%B5%9C%EA%B7%9C%EB%B9%88_%EA%B8%B0%EA%B3%84%ED%95%99%EC%8A%B5%EC%8B%A4%EC%8A%B5_%EA%B8%B0%EB%A7%90_%EA%B0%9C%EB%B3%84_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8.ipynb`
   (또는 Colab에서 `파일 → 노트북 열기 → GitHub` 탭에 이 저장소 주소를 입력)
2. 메뉴에서 `런타임 → 모두 실행`을 누릅니다.
3. 첫 번째 코드 셀이 이 저장소를 자동으로 내려받고(`git clone`) 저장소 폴더로 이동하므로, **데이터를 따로 업로드할 필요가 없습니다.**
4. 전체 실행에는 약 3~6분이 걸립니다.

참고: `data/kepler_koi.csv`가 없는 환경에서 실행하면 노트북이 NASA Exoplanet Archive에서 같은 컬럼으로 데이터를 내려받아 `data/` 폴더에 저장합니다.
