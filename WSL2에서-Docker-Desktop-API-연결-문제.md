# 문제 정의
WSL2에서 Nest Js 백엔드 실행 시 Docker Desktop API 연결 실패로 컨테이너 생성불가
# 원인
WSL2에서 127.0.0.1로 docker desktop에 접근을 못함
# 해결
.wslconfig 파일 내부에 아래 설정을 추가
``` 
[wsl2]
networkingMode=mirrored
```

---

# 원인 분석
## 문제 발생 지점
sandbox.service.ts의 async createContainer 함수 내부의 아래 요청이 실패 함   
https://github.com/guune/LearnDocker-Refactored/blob/dev/backend/src/sandbox/sandbox.service.ts#L110
```ts
const { data } = await this.httpService.axiosRef.post(
    `${process.env.SANDBOX_URL}/containers/create`,  // http://127.0.0.1:2375
     requestBody
);
```

## 문제 진단 과정
nest 서버 내부에서 http://127.0.0.1:2375 요청 자체가 안 되는 것을 확인
### 서버를 Wsl2 말고 윈도우에서 실행
잘 되는 것을 확인   
Wsl2 관련 문제인것을 파악

```bash
# Windows에서 테스트 → 성공
curl.exe http://127.0.0.1:2375/version
```

### 포트 바인딩 확인

```bash
netstat -an | findstr 2375
# TCP    127.0.0.1:2375    0.0.0.0:0    LISTENING
```

### WSL2에서 다양한 접근 시도
```bash
# 시도 1: localhost
$ curl http://127.0.0.1:2375/version
# 결과: curl: (7) Failed to connect to 127.0.0.1 port 2375: Connection refused


# 시도 2: host.docker.internal
$ curl http://host.docker.internal:2375/version
# 결과: curl: (7) Failed to connect to 127.0.0.1 port 2375: Connection refused


# 시도 3: Windows IP
$ curl http://192.168.xxx.xxx:2375/version
# 결과: curl: (7) Failed to connect to 127.0.0.1 port 2375: Connection refused

```

## 해결
### 적용 방법
1. Windows에서 `.wslconfig` 파일 생성/편집
```powershell
   notepad "$env:USERPROFILE\.wslconfig"
```

2. 아래 내용 추가
```ini
   [wsl2]
   networkingMode=mirrored
```

3. WSL 재시작
```powershell
   wsl --shutdown
   wsl
```

4. 연결 확인
```bash
   curl http://127.0.0.1:2375/version
   # 성공 시 JSON 응답 반환
```

### 참고
- 동일 이슈: https://github.com/microsoft/WSL/issues/5211#issuecomment-1783883702


---
## 알게 된 점
### WSL vs WSL2 네트워크 구조
Microsoft Learn 문서에 따르면, WSL2는 고유한 IP를 가진 별도의 네트워크 어댑터를 사용
https://learn.microsoft.com/ko-kr/windows/wsl/networking#mirrored-mode-networking  
따라서 Docker Desktop이 'localhost'에만 포트를 개방할 경우, 외부 네트워크로 간주되는 WSL2에서는 해당 포트에 접근할 수 없음 
Linux에서 Windows 네트워킹 앱 액세스를 하려면 호스트 컴퓨터의 IP 주소를 가져와야 함(docker desktop은 불가)


### 다른 해결 방법 및 시도
#### 호스트 컴퓨터 IP
Docker desktop의 경우 호스트 컴퓨터 ip로는 부족함 Docker Desktop이 `127.0.0.1`에만 바인딩했기 때문에, Windows의 다른 IP(192.168.x.x)로 접근해도 거부됨

#### Socat 사용
wsl 터미널에서 밑의 명령어를 실행   
`sudo socat TCP-LISTEN:2375,bind=127.0.0.1,reuseaddr,fork UNIX-CONNECT:/var/run/docker.sock &"`   
잘 되는 것을 확인, 터미널 종료시 다시 설정 해야 함

#### Windows 포트 프록시
`netsh interface portproxy add v4tov4 listenport=포트 connectaddress=타겟IP ...`   
잘 되는 것을 확인, 영구적인 설정


