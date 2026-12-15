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
  This is an individual research project that analyzed the co-authorship relationships among academic journals as a network using bibliographic data from 2,884 papers published by 163 professors in the field of library and information science over the past 10 years. With journals as nodes and co-authors who published papers in both journals as edges, the study examined how 228 journals are connected.

  First, I used Pandas to clean up missing values and column names, and standardized the names of academic journals that appeared under multiple spellings. Next, I used NetworkX to calculate degree centrality, betweenness centrality, clustering coefficient, and density, and compared the graphs using various layouts, such as Spring, Circular, and Kamada-Kawai. I then imported the data into Gephi and re-visualized the network using the Yifan Hu and ForceAtlas 2 layouts, based on modularity clusters, eigenvector centrality, and the number of triangles.

  As a result, about 10 academic journals, including the Journal of the Korean Society for Library and Information Science, the Journal of the Korean Library and Information Science Society, and the Journal of the Korean Society for Information Management, formed the core of the network. This indicated that while collaborative research was thriving, research outputs were concentrated in a limited number of journals.
note:
  ko: "주요 수치: 밀도 0.065, 평균 결집계수 0.899 (Gephi 0.919), 모듈성 0.478, 평균 연결 수 14.7"
  en: "Key metrics: Density 0.065, average clustering coefficient 0.899 (Gephi 0.919), modularity 0.478, average degree 14.7"
cover:
  src: ./thesis-network/modularity.jpg
  alt: 학술지 공저 네트워크를 Gephi에서 모듈성 군집별 색으로 나눈 그래프
gallery:
  - src: ./thesis-network/forceatlas.jpg
    alt: ForceAtlas 2 레이아웃으로 노드를 풀어 놓은 학술지 네트워크
    wide: true
  - src: ./thesis-network/yifanhu.jpg
    alt: Yifan Hu 레이아웃으로 그린 학술지 네트워크의 기본 형태
  - src: ./thesis-network/triangles.jpg
    alt: 삼각형 수를 기준으로 노드 색을 나눈 학술지 네트워크
---

문헌정보학 분야 교수 163명이 최근 10년간 발표한 논문 2,884건의 서지 데이터를 활용해, 학술지 사이의 공저 관계를 네트워크로 분석한 개인 과제이다. 학술지를 노드로, 두 학술지에 모두 논문을 실은 공통 저자를 엣지로 두고 228개 학술지가 어떻게 연결되어 있는지 살펴보았다.

먼저 Pandas로 빈 값과 열 이름을 정리하고, 같은 학술지가 여러 표기로 적힌 경우를 하나로 통일했다. 이어서 NetworkX로 연결 중심성, 매개 중심성, 결집계수, 밀도를 계산하고 Spring, Circular, Kamada-Kawai 등 여러 레이아웃으로 그래프를 비교했다. 이후 Gephi로 옮겨 Yifan Hu와 ForceAtlas 2 레이아웃 위에서 모듈성(Modularity) 군집, 고유벡터 중심성, 삼각형 수를 기준으로 네트워크를 다시 시각화했다.

그 결과 한국문헌정보학회지, 한국도서관·정보학회지, 정보관리학회지 등 10개 남짓한 학술지가 연결망의 중심을 이루고 있었다. 이는 공동 연구가 활발하게 이루어지는 동시에, 연구 성과가 일부 학술지에 편중되어 게시되고 있음을 보여 주었다.
