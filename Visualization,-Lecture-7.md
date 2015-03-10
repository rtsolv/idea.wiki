Data Visualization
Process & Graphs

Process

target
- 프로젝트의 목표
- 어떤 문제에 대해 답을 찾을 것인지

- 당연히 처음에 해야하는 일이지만, 문제도 정의하지 않고 스케치부터 하는 사람들이 많음

translate
질문, 데이터의 변환?

design
프로그래밍 없이 펜, 종이로 스케칭

implement
구현

validate
peer validation 서로 비판

evaluate
다른 사람의 피드백


사실은 이렇게 선형적이진 않음 (두 번째 이미지)

- 사용자 중심 디자인
- 유용성 공학
- 참여적 디자인


target

- 특정 분야를 선택
- 연구 질문을 정의
- 데이터를 발견, 정제 (올바른 종류의 데이터를 찾는게 중요)

여기서 부터 예를 들어 설명

사진 설명
오른쪽은 머라야? 교수님이랑 같은 그룹의 포스닥, 지노믹 데이터를 광범위하게 다루고 있음
왼쪽은 지노믹 데이터를 다루는 생물학자, 머라야의 domain specific한 질문을 도와줌
이렇게 다른 도메인의 사람과 함께하는 상황이 흔함
이런류의 translate와 이해는 어려움, 다른 도메인의 언어를 이해해야 함

- 탐색적 데이터 분석 (R, Python, 액셀, 타블로)
  - 빠르게 시각화 가능 (동적이진 않고, 정적이지만 감을 얻기위함)
- transform & summarize
  - aggregation, 두 데이터를 합치기, 마사징, ...
- formulate data analysis task
tasks와 연구 질문은 어떻게 다른지?
tasks는 보다 고차원적 일반적
대표적인 tasks : 비교, 검색, 분포보기, 도메인 독립적(서로 다른 도메인에서 같음)

- gene expression 비교 **3D table**로 변환
- 대사 경로 **방향성 그래프**
- 유사도 점수
  - 시계열 데이터 aggregate
  - Pearson, S
**정량적 값**
- **이진 트리**

빨간색 글씨의 형태로 추상화, 변환

design
- 아이디어를 만드는것이 중요, 스케치가 빠름
- 스토리, 이걸 누르면 저기로 이동 등등을 생각

implement
- ..
- 자료 구조 정의
- 효율적인 알고리즘 찾기

- 트리
- gene expression 데이터의 시계열 그래프
- 히트맵

- 앞에 두 단계는 what
- 뒤에 두 단계는 how

학생들의 대답은 how가 더 오래 걸릴것이라고 생각
실제 도메인 과학자들과 일 할때는? 80 20
무엇을 하는지에 대해 다른 사람을 이해시키는게 어려움
- 조언 : 다른 사람이 무엇을 할거라고 추정하지 말라


validate

- 시각화가 효과적인가?
- 업무를 도와주는가? (실제로 질문에 대한 답을 주는가?)
- 새로운 인사이트를 주는가?

시각화 개발의 방법론적인 접근은 ...??
의미?

Process Book

시간 순서대로 내린 결정들 ..
분야 선택 부터 (왜 이 분야를 선택했는지)
tasks를 설명
데이터는 어떻게 수집했는지 ..
대자인 스케치를 포함한 모든 단계

http://www.cs171.org/2015/fame/
여기서 Processs Book을 참고할 수 있음


시각화 분류
사람들이 실제로 어떻게 하는지 보기위해 웹을 긁어냈다. 과학, 경제 저널, 잡지, 신문 등..

tasks(과제)에 따른 분류
- 비교
- 분포
- 관계
- 구성

비교

서로 다른 속성의 양을 비교

Bar Chart

Bar Graph의 이슈

- 길이
- 방향
- 음의 값

부시 정부와 오바마 정부의 실업률

위와 같이 음의값, 양의값 모두 같은 색조를 사용하는 것을 추천

Waterfall Chart

지출, 수입

Bars vs. Lines

선은 추세를 나타냄. categorical 데이터에 사용하지 말 것. 비교하는데 사용하지 말 것.

Dot Plots

각각의 category에 대한 여러 개의 값


Trands Over Time

시간에 따른 추세를 보여줄 때
line graph


날씨 시각화
진한 세로선 현재 온도
커서를 올리면 90 percentile, 75 percentile 등이 표시됨, min, max도 표시 (역대 기록?)
zoom out 하면 line 차트로도 변함 (aggregate 됨), 높낮이 비교 가능해짐

실제 데이터, 트랜드

Aspect Ratio
어떤것이 좋을까?

