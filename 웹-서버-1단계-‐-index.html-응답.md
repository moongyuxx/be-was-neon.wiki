# 웹 서버 1단계 - index.html 응답

    
- 기존 파일 구조와 역할 파악
    1. WebServer.java
        
        서버의 메인 클래스로, 클라이언트 연결을 기다리고 각 연결을 처리할 RequestHandler를 스레드로 실행하는 코드
        
        - 자바에서 new ServerSocket(port)만 하면 socket(), bind(), listen() 을 내부적으로 자동으로 처리해줌 → 이 한 줄에 위 3개 작업이 **모두 들어가 있음**
            - 자바의 ServerSocket 내부 구조
                
                자바의 ServerSocket 생성자는 내부적으로 이렇게 동작함
                
                ```java
                public ServerSocket(int port) throws IOException {
                    this(port, 50, null); //50은 백로그 큐의 크기 (pending connection queue)
                }
                ```
                
                - 백도그 큐: listen 상태의 서버 소켓에 연결하고자 하는 클라이언트의 요청들이 저장되는 곳
                
                그리고 내부적으로 socket(TCP소켓 생성), bind(지정된 포트로 바인딩), listen(연결 대기 상태로 진입)을 호출함
                
        
        ```java
        ServerSocket listenSocket = new ServerSocket(port); // 포트(기본 8080)를 열고 서버 실행
        Socket connection = listenSocket.accept(); // 클라이언트 접속 기다리기
        new Thread(new RequestHandler(connection)).start(); // 요청 처리 쓰레드 실행
        ```
        
        지금의 WebServer.java는 멀티 스레드 기반 → 아주 기본적인 수준, 개선 필요
        
        ```java
        while ((connection = listenSocket.accept()) != null) {
            Thread thread = new Thread(new RequestHandler(connection)); //핵심!
            thread.start();
        }
        ```
        
        → 클라이언트가 접속하면 Socket 연결을 생성하고(accept())
        
        → RequestHandler 인스턴스를 새로 만들고
        
        - `RequestHandler` 인스턴스란?
            1. 클라이언트가 접속하면, 브라우저랑 연결된 소켓이 생기고
                
                ```java
                Socket connection = listenSocket.accept();
                ```
                
            2. 그걸 처리할 담당자를 만든다.
                
                ```java
                RequestHandler handler = new RequestHandler(connection);
                ```
                
                → 이 줄이 바로 “RequestHandler 인스턴스를 만든다”는 말
                
                즉, 클라이언트 1명 = RequestHandler 1명
                
                이렇게 각각의 클라이언트 요청을 처리하는 객체가 만들어지는 것
                
            3. 만든 인스턴스를 쓰레드에 넘김 → 클라이언트 요청을 처리할 별도 스레드가 생김
                
                ```java
                Thread thread = new Thread(new RequestHandler(connection));
                thread.start(); //실행 시작
                ```
                
            
            비유하면,
            
            - `RequestHandler` = **직원 매뉴얼**
            - `new RequestHandler(...)` = **직원 한 명 채용**
            - `Thread` = **직원이 일하는 자리**
            - `.start()` = **직원이 실제로 일 시작함**
        
        → 이를 새로운 Thread로 감싸서 실행
        
        즉, 클라이언트 1명당 1개의 스레드가 만들어지고 요청을 처리함 (기본적인 멀티스레드 서버 형태)
        
        - 개선이 필요한 이유
            
            **문제점**
            
            - 클라이언트 수가 많아지면 Thread가 무한히 만들어짐 → 메모리 고갈 가능성
            - Thread는 생성 비용이 비쌈 → 성능 저하
            - 요청 처리 로직이 블로킹 I/O라 비효율적
                - 블로킹 I/O: 클라이언트 연경 요청이 올 떄까지 호출한 쓰레드를 멈추가 하는 방식
                - Java의 ServerSocket 클래스의 accept() 메서드, RequestHandler 내부에서 사용하는 InputStream과 OutputStream 역시 기본적으로 블로킹 방식으로 동작
                    - **accept() 메서드:** 클라이언트 연결 요청이 올 때까지 대기(블로킹)하며, 연결 수락 시 새로운 Socket을 반환합니다.
                    - **RequestHandler 내부 I/O 처리:** 클라이언트로부터 요청을 읽거나 응답을 쓸 때, 해당 스트림에서 데이터가 준비될 때까지 블로킹되므로, 처리 완료 전까지 스레드가 다른 작업을 할 수 없습니다.
            
            **개선 방향**
            
            미션의 학습 목표:  “기존의 프로젝트는 JavaThread 기반으로 작성되어 있다. 이를 Concurrent 패키지를 사용하도록 변경한다.
            
            - `Executors.newFixedThreadPool(n)` → 일정 수의 스레드만 유지
                - 미리 n개의 스레드를 생성해 놓고, 요청이 들어올 때마다 이 스레드들을 재사용하는 고정 크기의 스레드 풀을 만든다.
            - `ExecutorService.submit(new RequestHandler(...))` 형태로 실행
                - 위에서 생성한 ExecutorService(즉, 스레드 풀)를 사용하여 작업(Runnable 객체인 RequestHandler)을 제출한다는 의미 → sumit() 메서드는 지정된 작업을 실행 가능한 스레드 풀에 전달하여, 그 작업이 실행되도록 합니다.
            - 필요에 따라 ThreadPoolExecutor로 직접 설정
                - Excutors가 제공하는 메서드들은 편리하게 기본 설정의 스레풀을 만들어 주지만, 경우에 따라 더 세미한 제어(스레드 풀의 큐 크기, 스레드 유지 기간, 스레드 생성 정책 등)가 필요할때 ThreadPoolExcutor 클래스를 직접 사용합니다.

    2. RequestHandler.java
        
        클라이언트 하나의 요청을 처리하는 로직이 들어있는 클래스로, 현재는 단순하게 Hello World만 응답하고 있음.
        
        ```java
        InputStream in = connection.getInputStream(); // 요청 입력
        OutputStream out = connection.getOutputStream(); // 응답 출력
        
        byte[] body = "<h1>Hello World</h1>".getBytes(); // 응답 내용
        response200Header(dos, body.length);             // 200 OK 헤더 출력
        responseBody(dos, body);                         // 바디 전송
        ```
        
        - HTPP는 바이트 기반 프로토콜
            
            `"<h1>Hello World</h1>".getBytes();` 부분을 보면 문자열을 바이트배열(byte[])로 변환하고 있음. 이게 HTTP 응답 바디로 전송될 실제 데이터
            
            왜 바이트 배열로 처리할까?
            
            1. HTPP는 바이트 기반 프로토콜
                - HTTP는 텍스트처럼 보이지만, 네트워크에서는 전부 바이트로 전송됨
                - 따라서 문자열을 보내려면 반드시 바이트 배열로 인코딩해서 보내야 함
            2. 다양한 데이터 전송을 위해
                - 이미지, PDF, CSS, JS 같은 텍스트가 아닌 바이너리 파일도 바디에 포함됨
                - 그런 파일들은 애초에 byte[] 형태로 읽어야 하니가, 통일성 있게 처리하기 위해 바디는 항상 byte[]로 다룸
            3. OutStream은 바이트 기반
                - `OutputStream`과 `DataOutputStream`은 문자열이 아니라 바이트를 다룸
                    - `DataOutputStream`
                        - `OutputStream`은 가장 기본적인 바이트 출력 스트림이고,
                        - `DataOutputStream`은 `OutputStream`을 확장하여 자바 기본 자료형을 손쉽게 출력할 수 있도록 도와주는 클래스(`OutputStream`을 상속하는 클래스이며, 이를 감싸서 사용(wrapping)), Java의 기본 자료형(예: int, double, boolean, UTF-8 문자열 등)을 **플랫폼 독립적인** 방식으로 출력하는 메서드를 제공
                        
                        DataOutputStream은 단순히 문자열 뿐만 아니라 int, long, double, boolean 등 다양한 기본 자료형을 직접 메서드로 출력할 수 있습니다.
                        
                        예를 들어, `writeInt(123)`를 호출하면 int를 4바이트의 플랫폼 독립적(binary) 형태로 출력합니다.
                        
                        만약 단순 OutputStream만 사용한다면, int를 바이트 배열로 변환하는 작업 등을 직접 구현해야 합니다.
                        
                - 그래서 문자열도 `.getBytes()`로 바꿔서 전송

        - **HTTP응답의 구조**
            
            브라우저가 서버에 요청을 보내면, 서버는 응답(response)를 아래처럼 두 부분(헤더, 바디)으로 나눠서 보냄
            
            헤더와 바디는 **빈 줄(\r\n)** 로 구분됨
            
            ```java
            HTTP/1.1 200 OK          ← 🎯 ① 응답 헤더 (response header)
            Content-Type: text/html
            Content-Length: 27
            
            <h1>Hello World</h1>     ← 🎯 ② 응답 바디 (response body)
            ```
            
            1. 응답 헤더(Response Header)
                
                브라우저에게 “이 응답은 이런 형식이야”라고 알려주는 메타 정보
                
                대표적인 응답 헤더들:
                
                | 헤더 | 의미 |
                | --- | --- |
                | `HTTP/1.1 200 OK` | 상태 코드 (성공: 200, 실패: 404, 등) |
                | `Content-Type: text/html` | 응답 내용의 타입 (html, 이미지 등) |
                | `Content-Length: 27` | 바디 길이 (바이트 수) |
                | `Set-Cookie` | 쿠키 설정할 때 사용 |
                | `Location` | 리다이렉트 주소 등 |
            2. 응답 바디(Response Body)
                
                실제 브라우저에 표시되는 내용(HTML, 이미지, CSS, JSON 등)
                
                ```java
                <h1>Hello World</h1>
                ```
                
                → 이게 브라우저에 그려지는 실체
                
            
            현재 코드에서는?
            
            **response200Header** → 브라우저에게 “응답의 규칙”을 알려주는 메타 정보 전송
            
            ```java
            private void response200Header(DataOutputStream dos, int lengthOfBodyContent) {
                dos.writeBytes("HTTP/1.1 200 OK\r\n");
                dos.writeBytes("Content-Type: text/html;charset=utf-8\r\n"); //하드코딩된 문자열 응답 -> ontent-Type: text/html을 명시적으로 써야 브라우저가 HTML로 보여줌
                dos.writeBytes("Content-Length: " + lengthOfBodyContent + "\r\n");
                dos.writeBytes("\r\n"); // 👈 헤더 끝
            }
            ```
            
            **responseBody** → 브라우저가 실제로 화면에 보여줄 데이터를 전송
            
            ```
            private void responseBody(DataOutputStream dos, byte[] body) {
                dos.write(body, 0, body.length);
            }
            ```
            
        - **브라우저는 Content-Type에 명시된 대로 인식**
            
            Content-Type을 지정하지 않으면 브라우저는 파일의 내용을 제대로 해석하지 못하거나, 기본값(대개 HTML 또는 plain text)으로 처리하게 됨.
            
            - header에서 지정: dos.writeBytes("Content-Type: text/html;charset=utf-8\r\n"); // 👈 여기!!
            
            브라우저가 그 타입(Content-Type)을 기준으로 결정
            
            | 요청된 파일 | Content-Type | 브라우저 반응 |
            | --- | --- | --- |
            | `index.html` | `text/html` | HTML로 렌더링 |
            | `style.css` | `text/css` | CSS로 인식해서 적용 |
            | `main.js` | `application/javascript` | JS 코드로 실행 |
            | `logo.png` | `image/png` | 이미지로 보여줌 |
            | `data.json` | `application/json` | JSON으로 파싱하거나 다운로드 |
            
            자바에서 처리하는 방법은 요청받은 파일 경로의 확장자를 보고 Content-Type을 동적으로 설정해줘도 됨. → 요청파싱 단계에서 처리
            
            예: `.html`이면 `text/html`, `.css`면 `text/css`로
            
            ```java
            private String getContentType(String path) {
                if (path.endsWith(".html")) return "text/html;charset=utf-8";
                if (path.endsWith(".css")) return "text/css";
                if (path.endsWith(".js")) return "application/javascript";
                if (path.endsWith(".json")) return "application/json";
                if (path.endsWith(".png")) return "image/png";
                if (path.endsWith(".jpg") || path.endsWith(".jpeg")) return "image/jpeg";
                return "application/octet-stream"; // 기본값: 바이너리
            }
            
            ```
            
            
            만약 Content-Type을 잘못 지정하거나 생략하면?
            
            - 브라우저가 **내용을 제대로 해석 못하거나**
            - **텍스트로 보여주거나**
            - **파일 다운로드**로 처리할 수도 있음

    3. User.java
        
        사용자 정보를 담은 모델 클래스 → `userId`, `password`, `name`, `email`을 필드로 가짐.
        
        ```java
        User user = new User("id", "pw", "name", "email");
        ```
        
        → 사용자 정보를 저장할 객체
        
        → 나중에 로그인이나 회원가입등의 기능에서 활용될 수 있음
        
    4. Database.java
        
        사용자 정보를 메모리에 저장하고 검색하는 기능을 가진 클래스
        
        현재는 단순한 HashMap으로만 구성되어 있고, 데이터베이스 없이 동작함
        
        ```java
        Database.addUser(user); // 사용자 추가
        User u = Database.findUserById("id"); // 사용자 조회
        ```
        
        → `User` 객체를 `userId` 기준으로 저장하고 검색하는 메모리 기반 저장소
        

---

## 1. 정적인 html 파일 응답

- [http://localhost:8080/index.html](http://localhost:8080/index.html) 로 접속했을 때 **`src/main/resources/static`** 디렉토리의 index.html 파일을 읽어 클라이언트에 응답한다.

즉, 클라이언트(브라우저)가  [http://localhost:8080/index.html](http://localhost:8080/index.html) 로 접속했을 때, 서버는 static/index 파일을 찾아서 해당 HTML을 HTTP 응답으로 되돌려주는 웹 서버를 만든다.

- Response Body로 문자열이 아니라, **"정적 파일(index.html)의 내용을 읽어서"** 응답해야 함.

구현순서

1. 요청을 받아서 경로를 추출해야 함
    
    ex) 요청 메시지의 첫 줄: GET /index.html HTTP/1.1
    
    여기서 `/index.html`을 추출해야 함 → 이걸 **파싱 클래스 `RequestParser`**로 분리!
    
    - 나중에 요청을 파싱하는 코드가 복잡해질 수 있기 때문에, 별도의 클래스로 관리하는게 관리하기 좋다고 생각해서 파싱 클래스로 분리함.
2. 추출한 경로에 해당하는 정적 파일을 찾고, 해당 파일의 내용을 읽고 응답.
    
    `src/main/resources/static/index.html` → 자바에서 클래스패스를 통해 리소스 파일을 불러올 수 있음
    
    읽은 내용을 바이트 배열로 만들고, 브라우저에 HTTP 응답으로 보냄 (dataoutputstream)
    
    - new File 로 읽는게 아니라, 클래스패스에서 리소스 읽는 방식 써야 함
        - 클래스패스(classpath 란?
            
            클래스패스란 말 그대로 클래스를 찾기 위한 경로이다.
            
            즉, JVM이 프로그램을 실행할 때, 클래스파일을 찾는데 기준이 되는 파일 경로를 말하는 것이다.
            
        
        자바 프로그램에서 `src/main/resources` 경로는 빌드 후 클래스패스에 들어가기 때문에,  파일을 읽을 때는 `getClass().getClassLoader().getResource()` 또는 `/static/index.html`을 리소스에서 찾는 방식을 써야 함.
        
        →  Gradle 빌드 시 `resources/` 폴더는 자동으로 `build/resources`로 복사되어 클래스패스에 올라감.
        
        → new File 로 읽는 게 아니라 클래스패스에서 리소스를 읽는 방식을 써야 함.
        
    - 로깅을 RequestParser 클래스에 넣을지 RequestHandler에 넣을지 고민 → RequestHandler
        
        로깅은 “무엇을 하는지”보다 “왜 필요한지” 가 중요
        
        - `RequestParser`는 단순히 **파싱만 책임**져야 함. → 테스트할 때나 재사용할때도 불필요한 로그가 계속 찍힘, 순수하게 파싱만 하는 클래스가 아니게 됨
        - 거기서 **로깅을 해버리면 "파싱"과 "로깅"이라는 두 책임이 섞이게 됨,**
        
        단일 책임 원칙(SRP: Single Responsibility Principle)을 위반하게 되는 것.
        
        **→ 로깅의 위치는 "맥락"이 있는 곳이 더 좋다**
        
    - 자바의 `Socket`과 `OutputStream`은 **close할 때 내부적으로 flush를 호출 / 현재는** `try-with-resources`가 자동으로 flush() 해 줌
        
        - 자바의 OutputStream은 **스트림(흐름)** 이기 때문에 `dos.write(header)` → `dos.write(body)` → `flush()` 순서대로 하나의 응답으로 전송됨
        
        지금 코드 보면 flush()호출이 딱히 없어 보이는데, **그럼에도 어떻게 브라우저로 응답이 잘 나가고, 화면도 잘 뜨는 거지?**
        
        → `*DataOutputStream`은 버퍼를 사용해서 일정량이 쌓일 때 까지 기다림, 하지만 몇 가지 상황에는 flish 자동 발생*
        
        1. *dos.flush() 호출*
        2. *소켓이 닫힐 때 자동 flush()*
        
        현재 코드는 `try-with-resources`가 자동으로 flush를 해주고 있어서 우리가 flush를 따로 안 해도 응답이 브라우저로 나간 것.
        
        - **`try-with-resources`란?**
            
            자바에서 자동으로 자원을 닫아주는 문법
            
            Java 7부터 try()안에 자원을 선언하면, 블록이 끝날 때 자동으로 close()가 호출 됨 
            
            - 우리 코드는 try -catch가 끝나면 자동으로  in.close(), out.close() 호출되고 → 소켓 닫힘 → flush 자동 호출됨
            - 소켓이 닫히면 내부의 버퍼도 flush()되고, 자원도 안전하게 해제됨
            
