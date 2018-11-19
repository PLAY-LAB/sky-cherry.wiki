## frontend/config/index.js 파일 수정<br/>
`host: 'localhost', // can be overwritten by process.env.HOST`<br/>
=> localhost 값을 변경 (ex: 192.168.10.0)

## frontend/src/main.js 파일 수정<br/>
`axios.defaults.baseURL = 'http://localhost:3000'`<br/>
=> http://localhost:3000 값을 변경 (ex: http://192.168.10.0:3000)
