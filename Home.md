✔️ BASE URL : 54.180.59.182:3300/


### User
* [GET] `/product ` - [제품 전체 조회](https://github.com/SOPT27thDesignSeminar3/29cm_Server/wiki/%E2%9C%94%EF%B8%8F--%EC%A0%9C%ED%92%88-%EC%A0%84%EC%B2%B4-%EC%A1%B0%ED%9A%8C)
* [GET] `/product?category=closet` -  [카테고리 별 제품 (의류)](https://github.com/SOPT27thDesignSeminar3/29cm_Server/wiki/%E2%9C%94%EF%B8%8F-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B3%84-%EC%A0%9C%ED%92%88-(%EC%9D%98%EB%A5%98))
* [GET] `/product?category=bags` -  [카테고리 별 제품 (가방)](https://github.com/SOPT27thDesignSeminar3/29cm_Server/wiki/%E2%9C%94%EF%B8%8F--%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B3%84-%EC%A0%9C%ED%92%88-(%EA%B0%80%EB%B0%A9))
* [GET] `/product?category=shoes` -  [카테고리 별 제품 (신발)](https://github.com/SOPT27thDesignSeminar3/29cm_Server/wiki/%E2%9C%94%EF%B8%8F--%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B3%84-%EC%A0%9C%ED%92%88-(%EC%8B%A0%EB%B0%9C))





<br><br>
---

#### + @수아 : 서버 업데이트
EC2 접속 -> `ssh -i <pem_key>.pem ubuntu@54.180.59.182` <br>
프로젝트로 이동 -> `cd 29cm_server` <br>
마스터 브랜치 pull -> `git pull origin master` <br>
npm 모듈 설치한 게 있다면 -> `npm install` <br>
pm2에서 실행되는 서버 확인 -> `pm2 list` <br>
list에서 `29cm` restart -> `pm2 restart 29cm` <br> <br>

❗️ 주의 : master 브랜치에 오류가 난 상태로 pull 받기 절대 금지