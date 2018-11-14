### 구동 환경 설정 

#### Install Git
- Download : http://git-scm.com/download/win
- 참고 사이드 : http://library1008.tistory.com/51

#### Install Node.js (10.13.0 LTS)
- Download : https://nodejs.org/en/
* "Automatically install the necessary tools..." Check

#### Install Geth
- Download : https://geth.ethereum.org/downloads/

Start Geth
```
geth --rpc --rinkeby
```

#### Install MongoDB
- Download : https://www.mongodb.com/download-center/community
- 참고 사이드 : http://twinw.tistory.com/205

Start MongoDB
```
mkdir C:\mongodb\data\db
mongod.exe --dbpath "C:\mongodb\data\db" 
```

### Installing

Clone the repo
```
git clone https://github.com/PLAY-LAB/sky-cherry.git
cd sky-cherry
```

Install dependencies
```
npm install
npm install --prefix backend/
npm install --prefix frontend/
```

Set environment (vars)
```
cp .env.example backend/.env
```

Start server
```
npm start
```