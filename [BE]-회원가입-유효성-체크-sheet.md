1. 잘못된 데이터 형식(1)
* agreement 에는 'true', 'false'만 들어갈 수 있음
* agreement=gg

```http
POST /users HTTP/1.1
Host: 172.30.1.50:8080
Content-Length: 174
Cache-Control: max-age=0
Origin: http://172.30.1.50:8080
Upgrade-Insecure-Requests: 1
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.132 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Referer: http://172.30.1.50:8080/users/join/form
Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
Connection: close

userId=test&password=&name=%ED%85%8C%EC%8A%A4%ED%84%B0&birthday=2020-03-10&gender=female&email=tester%40sample.com&phoneNumber=010-1111-2222&interest=ski%2C+game&agreement=gg
```

2. 잘못된 데이터 형식(2)
* 정상 birthday 형식 : 0000-00-00
```http
userId=test&password=&name=%ED%85%8C%EC%8A%A4%ED%84%B0&birthday=2020&gender=female&email=tester%40sample.com&phoneNumber=010-1111-2222&interest=ski%2C+game&agreement=true
```

3. 잘못된 파라미터 
* password 가 아닌 pasword 로 전송
```http
userId=test&pasword=&name=%ED%85%8C%EC%8A%A4%ED%84%B0&birthday=2020-03-10&gender=female&email=tester%40sample.com&phoneNumber=010-1111-2222&interest=ski%2C+game&agreement=true
```
해결방안 2가지 <br>
→ (1) save 할 때, Exception을 잡아서 FailedJoinUserException 로 처리 <br>
→ (2) save 할 때 발생하는 DbActionExecutionException 을 바로 잡아서 처리