---
title: Thesis Network
order: 3
meta: ["Python, Gephi", "2024"]
year: "2024"
tools: Python, Gephi
type: Network analysis
stack:
  - label: Data
    items: Pandas, NumPy, SciPy (sparse matrix)
  - label: Analysis
    items: NetworkX (degree / betweenness centrality, clustering, density)
  - label: Visualization
    items: Matplotlib, Gephi (Yifan Hu, ForceAtlas 2, Modularity)
  - label: Environment
    items: Google Colab, Jupyter Notebook
en: |
  This is a personal project in which I converted 2,884 journal article records into a network, visualizing data that had previously only been viewable in tabular form into a structure that can be easily understood at a glance. I treated 228 academic journals as nodes and authors who published papers in both journals as edges.

  After cleaning the data using Pandas to remove missing values and standardize inconsistent notation, I created a graph using NetworkX and calculated metrics such as centrality, clustering coefficient, and density. I then visualized the same graph using various layouts, including Spring, Circular, and Kamada-Kawai, to compare how the same data can be interpreted differently depending on the layout.

  I then switched to Gephi and experimented with color-coding modularity clusters, eigenvector centrality, and the number of triangles on the Yifan Hu and ForceAtlas 2 layouts. I compared the values calculated by the code side-by-side with Gephi's results, carefully considering which values to select and how to arrange them to best convey the information. The analysis confirmed that a small number of academic journals form the core of the network.
cover:
  src: ./thesis-network/modularity.jpg
  alt: 학술지 네트워크를 ForceAtlas 2로 배치하고 모듈성 군집별 색으로 나눈 그래프. 매개 중심성 상위 학술지 이름이 표시되어 있다.
gallery:
  - src: ./thesis-network/gephi-core2.jpg
    alt: 과제 당시 Gephi에서 ForceAtlas 2로 풀어 놓고 군집별 색을 입힌 학술지 네트워크
    caption: ForceAtlas 2, Modularity
    credit: Gephi, 2024
  - src: ./thesis-network/betweenness.jpg
    alt: 매개 중심성 상위 10개 학술지와 그 사이 연결만 강조한 네트워크
    caption: Betweenness Centrality, Top 10
    credit: NetworkX
  - src: ./thesis-network/kamada.jpg
    alt: Kamada-Kawai 레이아웃으로 그린 같은 네트워크
    caption: Kamada-Kawai Layout
    credit: NetworkX
  - src: ./thesis-network/circular.jpg
    alt: Circular 레이아웃으로 그리고 중심 학술지 사이 연결만 강조한 같은 네트워크
    caption: Circular Layout, Core Journals
    credit: NetworkX
---

논문 서지 데이터 2,884건을 네트워크로 바꿔, 표로만 보던 데이터를 눈으로 읽을 수 있는 구조로 시각화해 본 개인 과제이다. 학술지 228개를 노드로, 두 학술지에 모두 논문을 실은 공통 저자를 엣지로 두었다.

Pandas로 빈 값과 표기가 제각각인 항목을 정리한 뒤, NetworkX로 그래프를 만들고 중심성, 결집계수, 밀도 같은 수치를 계산했다. 같은 그래프를 Spring, Circular, Kamada-Kawai 등 여러 레이아웃으로 그려 보며, 배치 방식에 따라 같은 데이터가 얼마나 다르게 읽히는지 비교했다.

이후 Gephi로 옮겨 Yifan Hu와 ForceAtlas 2 레이아웃 위에 모듈성 군집, 고유벡터 중심성, 삼각형 수를 색으로 입혀 보았다. 코드로 계산한 수치와 Gephi의 결과를 나란히 비교하며, 어떤 값을 골라 어떻게 배치해야 정보가 가장 잘 전달되는지를 고민한 과정이었다. 분석 결과, 소수의 학술지가 연결망의 중심을 이루고 있음을 확인했다.
