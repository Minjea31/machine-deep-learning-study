# 머신러닝·딥러닝 학습 노트

분류·회귀부터 CNN과 시퀀스 모델까지 실습한 Jupyter 노트북 모음입니다. 각 노트북의 코드와 저장된 출력으로 학습 과정을 살펴볼 수 있습니다.

| 주제 | 시작 노트북 |
| --- | --- |
| k-최근접 이웃 분류와 학습·테스트 분리 | [1장 예제](1_1장.ipynb), [2장 예제](2_2장.ipynb) |
| 회귀, 다항 특성, 규제 | [3장 회귀](3_2장.ipynb), [3장 다항 특성](3_3장.ipynb) |
| 로지스틱 회귀와 확률적 경사 하강법 | [4장 분류](4_1장.ipynb), [4장 SGD](4_2장.ipynb) |
| 결정 트리, 교차 검증, 앙상블 | [5장 결정 트리](5_1장.ipynb), [5장 앙상블](5_3장.ipynb) |
| 군집화와 차원 축소 | [6장 K-means](6_2장.ipynb), [6장 PCA](6_3장.ipynb) |
| 신경망과 CNN | [7장 신경망](7_1장.ipynb), [8장 CNN](8_2장.ipynb) |
| IMDB 리뷰와 시퀀스 모델 | [9장 리뷰 분류](9_2장.ipynb), [9장 시퀀스 모델](9_3장.ipynb) |

## 실행

가장 빠른 방법은 노트북 위쪽의 **Open in Colab** 링크를 사용하는 것입니다. 로컬에서는 아래 패키지를 설치하고 Jupyter에서 순서대로 셀을 실행합니다. 7–9장에는 TensorFlow도 필요합니다. 일부 셀은 인터넷에서 예제 데이터를 내려받습니다.

```bash
python -m pip install jupyter numpy pandas matplotlib scipy scikit-learn
jupyter notebook
```
