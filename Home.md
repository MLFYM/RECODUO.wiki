# 🎼들려듀오 | RECOduo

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
- 데이터 전처리 과정 | Open CV, dlib

### (2) 모델 최적화 과정

- CNN 모델링 | 실험결과 와 과정
- dlib | 실험결과 와 과정
- CNN Architectures 기술검토 자료

### (3) 추천 시스템 개발 과정

- 추천 시스템 기술검토 자료
- 활용 과정

### (4) 웹 개발

- 화면계획서
- 웹 관련 기술 구현 과정

### (5) 웹 배포

- 웹 배포 환경 선정과 구현 과정

## Results

- 시연 영상
- [발표자료](https://drive.google.com/file/d/11ZtXoEQgjOw4jGuIWMZKnXIshFqJnpUn/view?usp=sharing)
- [최종보고서](https://docs.google.com/document/d/10db44SoWi4kq3RwGVQv8VfmLgTn3HOCwciN_AvQHRkg/edit?usp=sharing)

## Meeting Logs

### (1) 주간 결과 보고

| Week  | 회의 | 비고 |
| :---: | :--: | :--: |
| 1주차 |  -   |  -   |
| 2주차 |  -   |  -   |
| 3주차 |  -   |  -   |
| 4주차 |  -   |  -   |

### (2) Daily Scrum & Meeting Logs

|    date    | scrum | wrap-up |
| :--------: | :---: | :-----: |
| 2020.03.03 |       |         |
| 2020.03.09 |       |         |
| 2020.03.23 |       |         |
| 2020.03.24 |       |         |
| 2020.03.30 |       |         |
| 2020.04.03 |       |         |
| 2020.04.06 |       |         |
| 2020.04.07 |       |         |
| 2020.04.10 |       |         |
| 2020.04.13 |       |         |
| 2020.04.17 |       |         |
| 2020.04.18 |       |         |
| 2020.04.21 |       |         |
| 2020.04.24 |       |         |
|            |       |         |
|            |       |         |
