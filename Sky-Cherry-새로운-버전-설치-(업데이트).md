# 새로운 버전의 소스코드 반영
```
cd "C:\sky-cherry" && git pull
```
# 실행
- 실행 중지 후 재시작 권장
```
npm start
```
## 실행 화면
- 좌측 상단 로고에 마우스를 오버하여 현재 버전 확인
![default](https://user-images.githubusercontent.com/6688008/48966976-668c7900-f01d-11e8-9cd0-118ab13f28c7.png)

## DB 초기화 (DB 스키마 변경으로 인해 필요시)
- Robo 3T 실행 후 Sky Cherry 디비에 접속
![default](https://user-images.githubusercontent.com/6688008/48967114-43fb5f80-f01f-11e8-9b2d-3002bbf6de2d.png)

- Collections에 System을 제외한 모든 테이블 삭제
![default](https://user-images.githubusercontent.com/6688008/48967115-43fb5f80-f01f-11e8-86d5-aa587a19db37.png)

- Sky Cherry 실행 
```
cd C:\sky-cherry
npm start
```

# 오류 대응 방법
## 새로운 버전의 소스코드 반영 오류 발생시
### 1. Delete Project
C:\sky-cherry 폴더 삭제
![default](https://user-images.githubusercontent.com/6688008/48966866-ca15a700-f01b-11e8-95f2-5e05bfc51fc9.png)

### 2. Installing

Clone the repo
```
cd C:\
git clone https://github.com/PLAY-LAB/sky-cherry.git
cd sky-cherry
```

Install dependencies
```
npm install
cd backend
npm install
cd ..
cd frontend
npm install
cd ..
```

Set environment (vars)
- **Slack에 있는 .env 복사하기**
```
copy C:\sky-cherry\.env.example C:\sky-cherry\backend\.env
```

Start server
```
npm start
```