# Source Update
```
cd "C:\sky-cherry" && git pull
npm start
```

# 실행 화면 
- 새로운 버전 확인
![default](https://user-images.githubusercontent.com/6688008/48966976-668c7900-f01d-11e8-9cd0-118ab13f28c7.png)


# 오류 대응 방법
## Source Update 오류 발생
### Delete Project
C:\sky-cherry 폴더 삭제
![default](https://user-images.githubusercontent.com/6688008/48966866-ca15a700-f01b-11e8-95f2-5e05bfc51fc9.png)

### Installing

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
move.env.example backend/.env
```

Start server
```
npm start
```