Welcome to the plus_connect6 wiki!


## AI 리스트

1. 랜덤 Ai
2. BadRobot AI 

아래 링크에서 펌.
https://bitbucket.org/BadRobot/connect6/src/360129b02273eef85994640a613b24617b7502d9/Connect6.c?at=master&fileviewer=file-view-default


## 논문 List 

| Year  | Title  |  특징 |  비고 | Citation  |
|---|---|---|---|---|
| 2005  | A new family of k-in-a-row games  | 육목 처음 소개, 기술적 기반도 소개  |   | 85  |
| 2010 | Job-Level Proof-Number Search for Connect6 |  |  | 40 |  
| 2011  | Two-Stage Monte Carlo Tree Search for Connect6  |   |   |  24 |
| 1995 | Go-Moku and Threat-Space Search | TSS(Threat-Space Search) 제안함 | 오목 기준 | 21 |
|  2015 | Alpha-Beta-TSS in Connect6   |  TSS 기반 향상 |   |  0??   |


## 내 정리

* 각 논문의 핵심은 대부분 'search space 를 어떻게 줄이느냐'
* 근데 depth-n 까지 내려갔을때 Win Node나 Lose Node 가 아니면 어떻게 score 를 부여하는지 명확하지 않음.
  * 2010논문엔 비슷한 내용이 있긴 한데 다른 논문에서 어떻게 구현했는지 궁금함. 
