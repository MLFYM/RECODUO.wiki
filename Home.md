# 🎼들려듀오 | RECODUO

> 들려듀오는 얼굴 감정 인식을 기반으로 하는 음악 추천 서비스 입니다. 
>
> 아래 문서는 서비스를 구현하며 계획 단계부터 모델링, 실험과정(aka. 노가다ㅠ), 배포 과정까지 모두 정리한 기술 블로그 입니다.

## Plans

- [기획제안서 | AIhub의 K-FACE 데이터 신청서](https://docs.google.com/document/d/1y8NRrTdTMb1Fd8fTSYI9nTxsFX0oAWJ7IEJWWSZh9Fc/edit?usp=sharing)
- [일정계획표](----)
- [Open CV 기술검토 자료](----)

## Process

### (1) 데이터 수집 및 전처리 과정

- [데이터 수집 | Aihub의 K-FACE, FFHQ-datasets](https://github.com/MLFYM/RECODUO/blob/master/technical_blog/02_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91%20%EB%B0%8F%20%EC%A0%84%EC%B2%98%EB%A6%AC/01_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91.md#inbox_tray%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%88%98%EC%A7%91)
- [감정 분류 방법 | With 참고논문 해설](https://github.com/MLFYM/RECODUO/blob/master/technical_blog/02_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91%20%EB%B0%8F%20%EC%A0%84%EC%B2%98%EB%A6%AC/02_%EA%B0%90%EC%A0%95%20%EB%B6%84%EB%A5%98%20%EB%B0%8F%20%EB%9D%BC%EB%B2%A8%EB%A7%81.md#label%EA%B0%90%EC%A0%95-class-%EC%84%A4%EC%A0%95-%EB%B0%8F-%EB%9D%BC%EB%B2%A8%EB%A7%81)
- [데이터 전처리 과정 | Open CV, dlib](https://github.com/MLFYM/RECODUO/blob/master/technical_blog/02_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91%20%EB%B0%8F%20%EC%A0%84%EC%B2%98%EB%A6%AC/03_%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%A0%84%EC%B2%98%EB%A6%AC.md#scissors%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%84%EC%B2%98%EB%A6%AC)

### (2) 모델 최적화 과정

- [CNN 모델링 | 실험결과 와 과정](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/wiki_CNN%20%EB%AA%A8%EB%8D%B8%EB%A7%81.md#hourglass_flowing_sand%EB%AA%A8%EB%8D%B8%EB%A7%81)
- [dlib | 실험결과 와 과정](---)
- [CNN Architectures 기술검토 자료](https://github.com/jglee087/AI-ImageCourse/blob/master/FinalProject/Documents/CNN_Architecture.md#0-ilsvrc)

### (3) 추천 시스템 개발 과정

- [추천 시스템 기술검토 자료](https://github.com/MLFYM/RECODUO/blob/master/technical_blog/04_%EC%B6%94%EC%B2%9C%EC%8B%9C%EC%8A%A4%ED%85%9C/RecommendationSystem.md#recommender-system)
- [활용 과정](---)

### (4) 웹 개발

- [화면계획서](https://ovenapp.io/project/odeRzGu7aRC9rHH1lafq2Ccf786YxWt5#7hIOs)
- [웹 관련 기술 구현 과정](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/wiki_%EC%9B%B9%20%EC%84%9C%EB%B9%84%EC%8A%A4%20%EA%B0%9C%EB%B0%9C.md#wrench%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%9C%EB%B0%9C)

### (5) 웹 배포

- [웹 배포 환경 선정과 구현 과정](---)

## Results

- [시연 영상](https://github.com/MLFYM/RECODUO#2-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%8B%9C%EC%97%B0-%EC%98%81%EC%83%81)
- [발표자료](https://drive.google.com/file/d/11ZtXoEQgjOw4jGuIWMZKnXIshFqJnpUn/view?usp=sharing)
- [최종보고서](https://docs.google.com/document/d/10db44SoWi4kq3RwGVQv8VfmLgTn3HOCwciN_AvQHRkg/edit?usp=sharing)

## Meeting Logs

### (1) 주간 보고 결과

| Week  | link |
| :---: | :--: |
| 1주차 |  [주간보고서](https://docs.google.com/presentation/d/1d4Q38EKM5ZK-xMyz-YJ3kpypbwOisCqEwwQ_srRgQxw/edit?usp=sharing)  |
| 2주차 |  [주간보고서](https://docs.google.com/presentation/d/1Pm3VIZK_jXp1ABIS6xS3Q110hspsmL9EeklV1EEFc2k/edit?usp=sharing)  |
| 3주차 |  [주간보고서](https://docs.google.com/presentation/d/1q0P0Uk30RZuarflVQKr7TTMft7AR_-G4cGXjpKSI4kc/edit?usp=sharing)  |
| 4주차 |  [주간보고서](https://docs.google.com/presentation/d/1yGQN-wrxNqLpBoBLZAu0pvTZJ3ndSz7MxlvOCLlbif0/edit?usp=sharing)  | 

### (2) Daily Scrum & Meeting Logs

|    date    | link  | 
| :--------: | :---: | 
| 2020.03.09 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.03.09%20Meeting%20Log.md#20200309-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%9A%8C%EC%9D%98%EB%A1%9D) | 
| 2020.03.23 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.03.23%20Meeting%20Log.md#200323-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-log) | 
| 2020.03.31 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.03.31%20Meeting%20Log.md#200331-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-log) | 
| 2020.04.06 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.04.06%20Meeting%20Log.md#200406-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-log) | 
| 2020.04.21 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.04.21%20Meeting%20Log.md#200421-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-log) | 
| 2020.04.28 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.04.28%20Meeting%20Log.md#200428-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-log) | 
| 2020.05.01 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.05.01%20Meeting%20Log.md#200501-%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-log) | 
| 2020.05.07 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.05.07%20Meeting%20Log.md#final-project-log200507) | 
| 2020.05.15 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.05.15%20Meeting%20Log.md#final-project-log200515) | 
| 2020.05.18 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.05.18%20Meeting%20Log.md#final-project-log200518) | 
| 2020.05.28 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.05.28%20Meeting%20Log.md#final-project-log200528) | 
| 2020.06.09 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.06.09%20Meeting%20Log.md#final-project-log200609) | 
| 2020.06.18 | :fire:[link](https://github.com/WinterBlue16/MulticampusAI_FinalProject/blob/master/Meeting%20log/2020.06.18%20Meeting%20Log.md#final-project-log200618) | 



