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

### WSL2 네트워크 구조 (NAT vs Mirrored)
#### NAT 모드 (기본값):
[Microsoft 문서 참조](https://www.google.com/url?sa=E&q=https%3A%2F%2Flearn.microsoft.com%2Fko-kr%2Fwindows%2Fwsl%2Fnetworking)   
WSL2가 고유한 IP를 가진 별도의 가상 네트워크 어댑터 사용.   
Windows와 IP 대역이 다르므로 Windows의 localhost에 직접 접근 불가.   

#### Mirrored 모드 (해결책):   
WSL2가 Windows 호스트의 네트워크 인터페이스를 미러링함.   
핵심: Windows의 Loopback(127.0.0.1) 주소를 공유하게 됨.   
이로 인해 WSL2 내부에서 127.0.0.1 호출 시 Windows의 포트로 연결 가능.   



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


### Mirrored, Socat, 포트 프록시 비교
<img width="2144" height="700" alt="image" src="https://github.com/user-attachments/assets/6f4da20e-1130-4b17-a48f-ffe44844adc3" />


#### 그 외 위의 issue에서 제시된 해결책들
- /etc/resolv.conf 파일 안의 nameserver 옆에 적힌 IP 사용
- wsl1으로 롤백
- 방화벽 해제
- IPv6 비활성화
- 부팅 시(/etc/wsl.conf의 [boot]) 스크립트를 실행해 127.0.0.1을 현재 Windows IP로 치환
- .bashrc나 .zshenv에 스크립트를 넣어 WINDOWS_HOST_IP 같은 변수에 자동으로 IP를 저장해두고 사용
- Windows에서 실행 중인 서버 프로그램(예: DB, 웹서버)이 127.0.0.1(Localhost)만 듣지 말고, 0.0.0.0(모든 인터페이스)을 리스닝하도록 설정 변경.


