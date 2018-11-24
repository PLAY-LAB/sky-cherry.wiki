# Option. 1
```
cd "C:\sky-cherry" && git pull
```

# Option. 2
### Delete Project
C:\sky-cherry 폴더 삭제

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
copy .env.example backend/.env
```

Start server
```
npm start
```