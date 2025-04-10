# 네트워킹

> 자바의 정석 [Chapter 15 네트워킹] 내용 정리
> 
- 목차

---

# 1. 네트워킹(Networking)

네트워킹이란 두 대 이상의 컴퓨터를 케이블로 연결하여 네트워크를 구성하는 것을 말한다.

- 초기: 단 몇대의 컴퓨터로 구성됨
- 현대: 전 세계의 셀 수도 없는 컴퓨터들이 인터넷이라는 하나의 거대한 네트워크를 구성하고 있으며, 인터넷을 통해 다양하고 방대한 양의 데이터를 공유하는 것이 가능해짐

자바에서 제공하는 [java.net](http://java.net) 패키지를 사용하면 네트워크 어플리케이션의 데이터 통신 부분을 쉽게 작성할 수 있다.

## 1.1 클라이언트/서버(client / server)

‘클라이언트/서버’는 컴퓨터간의 역할로 구분하는 개념이다.

- server: 서비스를 제공하는 컴퓨터 (service provider)
- client: 서비스를 사용하면 컴퓨터 (service user)

서버가 제공하는 서비스의 종류에 따라 파일서버 / 메일서버 / 어플리케이션 서버 등이 있다.

서버에 접속하는 클라이언트의 수에 따라 하나의 서버가 여러 가지 서비스를 제공하기도 하고, 하나의 서비스를 여러 대의 서버로 제공하기도 한다.

서버가 서비스를 제공하기 위해서는 서버프로그램이 있어야 하고, 클라이언트가 서비스를 제공받기 위해서는 서버프로그램과 연결할 수 있는 클라이언트 프로그램이 있어야 한다.

예를 들어:

- 웹 서버에 접속하여 정보를 얻기 위해서는 웹브라우저(클라이언트 프로그램)가 필요하다.
- FTP서버에 접속해서 파일을 전송받기 위해서는 알FTP와 같은 FTP클라이언트 프로그램이 필요하다.

일반 pc의 경우 주로 서버에 접속하는 클라이언트 역할을 수행하지만, FTP Serv-U와 같은 FTP서버프로그램이나, Tomcat과 같은 웹서버프로그램을 설치하면 서버역할도 수행할 수 있다. 

- Tomcat 설치 → 웹서버가 됨
- MySQL 설치 → DB 서버가 됨
- FTP 프로그램 설치 → FTP 서버가 됨

소리바다 같은 파일공유 프로그램은 클라이언트프로그램과 서버프로그램을 하나로 합친 것으로, 클라이언트인 동시에 서버가 되어 컴퓨터로부터 파일을 가져오는 동시에 또 다른 컴퓨터에게 파일을 제공할 수 있다. (P2P 모델의 특징) 

- 서버기반 모델(server-based model): 네트워크를 구성할 때 전용서버를 두는 것
- P2P 모델(peer-to-peer model): 별도의 전용서버없이 각 클라이언트가 서버역할을 동시에 수행하는 것

---

## 1.2 IP 주소 (IP address)

컴퓨터(host)를 구별하는데 사용되는 고유한 값으로 인터넷에 연결된 모든 컴퓨터는 IP 주소를 갖는다.

- 4byte(32 bit)의 정수로 구성
- 4개의 정수가 마침표를 구분자로 ‘a.b.c.d’ 와 같은 형식으로 표현됨 (a,b,c,d는 0~225 사이의 정수)

IP 주소는 다시 네트워크주소와 호스트주소로 나눌 수 있고, 각각 몇 bit를 차지하는지는 네트워크를 어떻게 구성하는지에 따라 달라진다. 서로 다른 두 호스트의 IP주소의 네트워크가 같다는 것은 두 호스트가 같은 네트워크에 포함되어 있다는 것을 의미한다.

- IP주소와 서브넷 마스크를 비트연산자 ‘&’로 연산하면 IP주소에서 네트워크 주소만을 뽑아낼 수 있다.

---

## 1.3 InetAddress

자바에서는 IP주소를 다루기 위한 클래스로 InetAddress를 제공하며 다음과 같은 메서드가 정의되어 있다.

![image](https://github.com/user-attachments/assets/d78c1aae-47fe-4b18-90ec-cded73e87e2a)

- 예시
    
    **DNS = Domain Name System**
    
    → 사람들에게 친숙한 도메인 이름(예: google.com)**을 컴퓨터가 이해할 수 있는 IP 주소(예: 142.250.196.14)로 바꿔주는 시스템
    
    **InetAddress.getAllByName()**
    
    → 호스트명(도메인)에 연결된 모든 호스트의 ip주소 반환
    
    → 여러개의 ip주소가 나올 수 있는 이유
    
    예를 들어 [www.naver.com](http://www.naver.com/) 는 네이버의 서버지만, 그 서버는 여러 서버로 분산되어 있음 
    
    - 같은 도메인이여도 요청마다 다른 Ip 로 연결될 수 있음
    
    즉, 하나의 도메인이 여러 ip주소를 가질 수 있음.
    
    이걸 **DNS 라운드로빈** 이라고도 하고, **부하 분산(load balancing)** 목적으로 많이 사용됨
    
    - DNS 라운드로빈: 하나의 도메인 이름에 여러 개의 IP 주소를 등록해두고, DNS 요청이 올 때마다 순차적으로(IP 주소를 바꿔가며) 응답하는 방식
    - 목적:
        - 부하 분산(load balancing) :사용자 요청을 여러 서버에 나눠서 처리함
        - 장애 대비(failover) : 하나의 서버가 다운돼도 나머지 주소로 연결 가능
        - 지리적 분산(CDN): 한국에선 한국 서버로, 미국에선 미국 서버로 연결
    
    반대로, 하나의 ip주소에 여러 도메인이 연결될 수 있는데, 이를 **도메인 가상 호스팅(Name-based Virtual Hosting)** 이라고 함
    
    → 서버 한 대(혹은 한 Ip 주소만 가지고도, 여러 도메인은 운영할 수 있게 하기 위해
    
    → 같은 ip 주소를 가리키고 있기 때문에 여러 도메인을 구분할 수 없는 문제가 발생하지만,HTTP 1.1 부터는 이 문제를 해결함
    
    - 해결방법: Host 헤더 사용
        - HTTP 1.1부터는 **요청 헤더에 "Host" 필드를 꼭 포함하게 함.**  → 같은 IP에서도 도메인마다 콘텐츠를 다르게 제공 가능
    
    ```java
    import java.net.*;
    import java.util.*;
    
    class NetworkEx1 {
    	public static void main(String[] args) 
    	{
    		InetAddress ip = null;
    		InetAddress[] ipArr = null;
    
    		try {
    			ip = InetAddress.getByName("www.naver.com"); //host명을 DNS를 통해 IP주소로 변환(IP 주소를 갖는 InetAddress 객체를 반환)
    			System.out.println("getHostName() :"   +ip.getHostName());
    			System.out.println("getHostAddress() :"+ip.getHostAddress());
    			System.out.println("toString() :"      +ip.toString());
    
    			byte[] ipAddr = ip.getAddress(); //IP주소를 byte배열로 변환
    			System.out.println("getAddress() :"+Arrays.toString(ipAddr));
    			
    			/**
    			// ip.getAddress()는 IP 주소를 byte[] 형태로 반환함.
    			// Java 의 byte는 -128 ~127 범위 -> 예를 들어 192는 실제론 -64로 나옴
    			// 따라서 음수인 경우 +256을 해서 정수 0~255 범위의 IP로 바꾸는 것
    			// (getHostAddress() 사용하면 한번에)
    			**/
    			String result = "";
    			for(int i=0; i < ipAddr.length;i++) {
    				result += (ipAddr[i] < 0) ? ipAddr[i] + 256 : ipAddr[i];
    				result += "."; //실무에서는 마지막 '.' 제거
    			}
    			System.out.println("getAddress()+256 :"+result);
    			System.out.println();
    		} catch (UnknownHostException e) { //만약 호스트 정보 찾을 수 없으면 예외
    			e.printStackTrace();
    		}
    
    		try {
    			ip = InetAddress.getLocalHost(); //현재 컴퓨터(local host)의 ip 정보 반환 (반환값은 InetAddress 객체)
    			System.out.println("getHostName() :"   +ip.getHostName()); //호스트 이름 반환(문자열)
    			System.out.println("getHostAddress() :"+ip.getHostAddress()); //호스트의 ip주소 문자열로 반환
    			System.out.println();
    		} catch (UnknownHostException e) {
    			e.printStackTrace();
    		}
    		
    
    		try {
    			ipArr = InetAddress.getAllByName("www.naver.com"); //호스트명(도메인)에 연결된 모든 ip주소를 배열로 반환
    			for(int i=0; i < ipArr.length; i++) { //배열에 있는 각각의 InetAddress 객체 출력
    				System.out.println("ipArr["+i+"] :" + ipArr[i]);
    			}			
    		} catch (UnknownHostException e) {
    			e.printStackTrace();
    		}
    
    	} // main
    }
    ```
    
    실행결과
    
    ```java
    getHostName() : www.naver.com
    getHostAddress() : 223.130.200.104
    toString() : www.naver.com/223.130.200.104
    getAddress() : [-33, -126, -56, 104]
    getAddress()+256 :223.130.200.104.
    
    getHostName() : MYPC
    getHostAddress() : 192.168.0.5
    
    ipArr[0] : www.naver.com/223.130.200.104
    ipArr[1] : www.naver.com/223.130.195.200
    
    ```
    

---

## 1.4 URL(Uniform Resource Location)

URL은 인터넷에 존재하는 여러 서버들이 제공하는 자원에 접근할 수 있는 주소를 표현하기 위한 것으로

‘프로토콜://호스트명:포트번호/경로명/파일명?쿼리스트링#참조’ 형태로 이루어져 있다. (URL에서 포트번호, 쿼리, 참조는 생략 가능)

![image](https://github.com/user-attachments/assets/cdda82a4-a8bf-4caf-8f9a-ac93f3d47cff)
- HTTP프로토콜에서는 80번 포트를 사용하기 때문에 URL에서 포트번호를 생략하는 경우 80으로 간주한다. 각 프로토콜에 따라 통시에 사용하는 포트번호가 생략되면 각 프로토콜의 기본 포트가 사용된다.
    - 80은 웹서버
    - 8080은 was → 우리가 바꿀 수 있긴 함

자바에서는 URL을 다루기 위한 클래스로 URL클래스를 제공하며, 다음과 같은 메서드가 정의되어 있다.

![image](https://github.com/user-attachments/assets/985aa499-6c00-4c1f-90df-368a389c98e9)
- 예시
    
    URL 객체를 생성하는 방법은 다음과 같다
    
    ```java
    URL url = new URL("http://www.codechobo.com/sample/hello.html");
    URL url = new URL("www.codechobo.com", "/sample/hello.html");
    URL url = new URL("http", "www.codechobo.com", 80, "/sample/hello.html");
    ```
    
    예제
    
    - 출력 설명
        
        
        | 메서드 | 의미 | 결과 예시 |
        | --- | --- | --- |
        | `getAuthority()` | 호스트 + 포트 | `www.codechobo.com:80` |
        | `getContent()` | URL이 가리키는 리소스의 **내용** (스트림 반환 시도) | 보통 `null` 또는 InputStream |
        | `getDefaultPort()` | 프로토콜의 기본 포트 | `80` (http의 기본 포트) |
        | `getPort()` | 명시된 포트 (없으면 -1) | `80` |
        | `getFile()` | 경로 + 쿼리 | `/sample/hello.html?referer=javachobo` |
        | `getHost()` | 도메인(호스트 이름) | `www.codechobo.com` |
        | `getPath()` | 파일 경로만 | `/sample/hello.html` |
        | `getProtocol()` | 통신 프로토콜 | `http` |
        | `getQuery()` | 쿼리 스트링(매개변수) | `referer=javachobo` |
        | `getRef()` | 프래그먼트 (해시) | `index1` |
        | `getUserInfo()` | URL에 사용자 정보가 있을 때 | 없음 → `null` |
        | `toExternalForm()` | URL 전체 문자열 | 원래 그 URL 전체 문자열 |
        | `toURI()` | URL을 URI 객체로 변환 | `http://...` 형태의 URI 객체 |
    
    ```java
    import java.net.*;
    
    class NetworkEx2 {
    	public static void main(String args[]) throws Exception {
    		URL url = new URL("http://www.codechobo.com:80/sample/"+"hello.html?referer=javachobo#index1");
    
    		System.out.println("url.getAuthority():"+ url.getAuthority()); //호스트+포트 (www.codechobo.com:80)
    		System.out.println("url.getContent():"+ url.getContent()); //URL이 가리키는 리소스의 **내용** (스트림 반환 시도)
    		System.out.println("url.getDefaultPort():"+ url.getDefaultPort()); //프로토콜의 기본 포트(80)
    		System.out.println("url.getPort():"+ url.getPort()); //명시된 포트 (없으면 -1)
    		System.out.println("url.getFile():"+ url.getFile()); //경로 + 쿼리
    		System.out.println("url.getHost():"+ url.getHost()); //도메인(호스트 이름)
    		System.out.println("url.getPath():"+ url.getPath()); //파일 경로만
    		System.out.println("url.getProtocol():"+ url.getProtocol()); //통신 프로토콜
    		System.out.println("url.getQuery():"+ url.getQuery()); //쿼리 스트링(매개변수)
    		System.out.println("url.getRef():"+ url.getRef()); //프래그먼트(해시)
    		System.out.println("url.getUserInfo():"+ url.getUserInfo()); //URL에 사용자 정보가 있을 때 (없으면 null)
    		System.out.println("url.toExternalForm():"+ url.toExternalForm()); //원래 그 URL 전체 문자열
    		System.out.println("url.toURI():"+ url.toURI()); //url을 url 객체로 변환
    	}
    }
    ```
    
    `www.codechobo.com:80`
    
    실행결과
    
    ```java
    url.getAuthority():www.codechobo.com:80
    url.getContent():sun.net.www.protocol.http.HttpURLConnection$HttpInputStream@c17164
    url.getDefaultPort():80
    url.getPort():80
    url.getFile():/sample/hello.html?referer=javachobo
    url.getHost():www.codechobo.com
    url.getPath():/sample/hello.html
    url.getProtocol():http
    url.getQuery():referer=javachobo
    url.getRef():index1
    url.getUserInfo():null
    url.toExternalForm():http://www.codechobo.com:80/sample/hello.html?referer=javachobo#index1
    url.toURI():http://www.codechobo.com:80/sample/hello.html?referer=javachobo#index1
    
    ```
    

---

## URL Connection

URLConnection은 어플리케이션과 URL간의 통신연결을 나타내는 클래스의 최상위 클래스로, 추상클래스이다.

URLConnection을 상속받아 구현한 클래스로는 HttpURLConnection 과 JarURLConnection 있다.

- URL의 프로토콜이 http 프로토콜이라면, openConnection()은 HTTP URLConnection을 반환한다.

URLConnection을 사용해서 연결하고자하는 자원에 접근하고 읽고 쓰기를 할 수 있다.

- openConnection()은 URL클래스의 메서드
- HttpURLConnection은 sun.net.www.protocol.http 패키지에 속해 있다.

- 예시
    
    URLConnection을 생성하고 get 메서드들을 통해서 관련 정보를 얻어서 출력하는 예시
    
    - 설명
        
        
        | 메서드 | 의미 | 예시 설명 |
        | --- | --- | --- |
        | `getAllowUserInteraction()` | 사용자 입력 가능 여부 | 보통 `false` |
        | `getConnectTimeout()` | 연결 시도 최대 대기 시간 (ms) | 기본 `0` (무제한) |
        | `getContent()` | 자원의 실제 내용 → 보통 `InputStream` 객체 | `HttpInputStream@...` |
        | `getContentEncoding()` | 압축 인코딩 방식 (gzip 등) | `null` 또는 `gzip` |
        | `getContentLength()` | 콘텐츠 길이 (byte 단위) | 예: 1542 |
        | `getContentType()` | MIME 타입 | 예: `text/html`, `application/json` |
        | `getDate()` | 응답의 Date 헤더 값 | 밀리초 기준 시간 (timestamp) |
        | `getDefaultAllowUserInteraction()` | 기본 사용자 입력 허용 여부 | 보통 `false` |
        | `getDefaultUseCaches()` | 기본 캐시 사용 여부 | `true` |
        | `getDoInput()` | 입력 스트림 사용 가능 여부 | 보통 `true` |
        | `getDoOutput()` | 출력 스트림 사용 여부 (POST 등) | 보통 `false` |
        | `getExpiration()` | 캐시 만료 시간 | 보통 `0` (없음) |
        | `getHeaderFields()` | 전체 HTTP 응답 헤더 Map | key-value 구조 |
        | `getIfModifiedSince()` | 조건부 요청 기준 시간 | 기본 `0` |
        | `getLastModified()` | 마지막 수정 시간 | 웹 리소스의 최종 수정일 |
        | `getReadTimeout()` | 데이터 읽기 대기 시간 | 기본 `0` |
        | `getURL()` | 연결된 URL 객체 | `http://...` |
        | `getUseCaches()` | 캐시 사용 여부 | 보통 `true` |
    
    ```java
    import java.net.*;
    import java.io.*;
    
    public class NetworkEx3 {
    	public static void  main(String args[]) {
    		URL url = null;
    		String address = "http://www.codechobo.com/sample/hello.html";
    		String line = "";
    
    		try {
    			url = new URL(address);
    			URLConnection conn = url.openConnection(); //(Http) URLConnection 반환
    
    			System.out.println("conn.toString():"+conn);
    			System.out.println("getAllowUserInteraction():"+conn.getAllowUserInteraction()); //사용자입력가능여부(보통false0
    			System.out.println("getConnectTimeout():"+conn.getConnectTimeout()); //연결 시도 최대 대기 시간(ms) (기본0(무제한))
    			System.out.println("getContent():"+conn.getContent()); //자원의 실제 내용 (보통 Inputstream 객체)
    			System.out.println("getContentEncoding():"+conn.getContentEncoding());
    			System.out.println("getContentLength():"+conn.getContentLength());
    			System.out.println("getContentType():"+conn.getContentType());
    			System.out.println("getDate():"+conn.getDate());
    			System.out.println("getDefaultAllowUserInteraction():"+conn.getDefaultAllowUserInteraction());
    			System.out.println("getDefaultUseCaches():"+conn.getDefaultUseCaches());
    			System.out.println("getDoInput():"+conn.getDoInput());
    			System.out.println("getDoOutput():"+conn.getDoOutput());
    			System.out.println("getExpiration():"+conn.getExpiration());
    			System.out.println("getHeaderFields():"+conn.getHeaderFields());
    			System.out.println("getIfModifiedSince():"+conn.getIfModifiedSince());
    			System.out.println("getLastModified():"+conn.getLastModified());
    			System.out.println("getReadTimeout():"+conn.getReadTimeout());
    			System.out.println("getURL():"+conn.getURL());
    			System.out.println("getUseCaches():"+conn.getUseCaches());
    		} catch(Exception e) {
    			e.printStackTrace();
    		}
    	} // main
    }
    ```
    
    실행결과(예시)
    
    ```java
    conn.toString():sun.net.www.protocol.http.HttpURLConnection:http://www.codechobo.com/sample/hello.html
    getAllowUserInteraction():false
    getConnectTimeout():0
    getContent():sun.net.www.protocol.http.HttpURLConnection$HttpInputStream@5e91993f
    getContentEncoding():null
    getContentLength():1542
    getContentType():text/html
    getDate():1712463925000
    getDefaultAllowUserInteraction():false
    getDefaultUseCaches():true
    getDoInput():true
    getDoOutput():false
    getExpiration():0
    getHeaderFields():{null=[HTTP/1.1 200 OK], Content-Type=[text/html], Date=[...], ...}
    getIfModifiedSince():0
    getLastModified():1712462000000
    getReadTimeout():0
    getURL():http://www.codechobo.com/sample/hello.html
    getUseCaches():true
    
    ```
    
    URL에 연결하여 그 내용을 읽어오는 예제
    
    만일 URL이 유효하지 않으면 URL이 유효하지 앟으면 Malformed-URLException이 발생한다.
    
    읽어올 데이터가 문자데이터이기 때문에 BufferReader를 사용했다
    
    openStream()을 호출해서 URL의 InputStream을 얻은 이후로는 파일로부터 데이터를 읽는 것과 다르지 않다
    
    openStream()은 openConnection()을 호풀해서 URLConnecton을 얻은 다음, 여기에 다시 getInputStream()을 호출한 것과 같다. 즉, URL에 연결해서 InputStream을 얻는다.
    
    ```java
    import java.net.*;
    import java.io.*;
    
    public class NetworkEx4 {
    	public static void  main(String args[]) {
    		URL url = null;
    		BufferedReader input = null;
    		String address = "http://www.codechobo.com/sample/hello.html";
    		String line = "";
    
    		try {
    			url = new URL(address);
    
    		    input = new BufferedReader(new InputStreamReader(url.openStream()));
    
    			while((line=input.readLine()) !=null) {
    				System.out.println(line);
    			}
    			input.close();
    		} catch(Exception e) {
    			e.printStackTrace();
    		}
    	}
    }
    ```
    
    실행결과 예시
    
    ```java
    <!DOCTYPE html>
    <html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <h1>Hello, world!</h1>
    </body>
    </html>
    
    ```
    
    이전 예제와 유사한데, 텍스트 데이터가 아닌 이진 데이터를 읽어서 파일에 저장한다는 것만 다르다. 그래서 FileReader가 아닌 FileOutputStream을 사용하였다.
    
    ```java
    import java.net.*;
    import java.io.*;
    
    public class NetworkEx5 {
    	public static void  main(String args[]) {
    		URL url = null;
    		InputStream in = null;
    		FileOutputStream out = null;
    	    String address = "http://www.codechobo.com/book/src/javajungsuk_src.zip";
    
    		int ch = 0;
    
    		try {
    			url = new URL(address);
    			in = url.openStream();
    			out = new FileOutputStream("javajungsuk_src.zip");
    
    			while((ch=in.read()) !=-1) {
    				out.write(ch);
    			}
    			in.close();
    			out.close();
    		} catch(Exception e) {
    			e.printStackTrace();
    		}
    	} // main
    }
    ```
    

---

# 2. 소켓 프로그래밍

소켓 프로그래밍은 소켓을 이용한 통신 프로그래밍을 뜻한다.

- socket: 프로세스간의 통신에 사용되는 양쪽 끝단(endpoint)

자바에서는 [java.net](http://java.net) 패키지를 통해 소켓 프로그래밍을 지원하는데, 소켓통신에 사용되는 프로토콜에 따라 다른 종류의 소켓을 구현하여 제공한다. 

---

## 2.1 TCP / UDP

TCP/IP 프로토콜은 이기종 시스템간의 통신을 위한 표준 프로토콜로 프로토콜의 집합이다.

TCP와 UDP 모두 TCP/IP 프로토콜(TCP/IP protocol suites)에 포함되어 있으며, OSI 7계틍의 전송계층(transport layer)에 해당하는 프로토콜이다.

TCP와 UDP는 전송방식이 다르며, 어플리케이션에 따라 적절한 프로토콜을 선택하여 사용하도록 하자.

![image](https://github.com/user-attachments/assets/0d3f44c3-3899-48d8-8dab-f0231be5fdc1)

- 실제로 “항상” UDP가 빠르진 않음
    
    흔히 UDP는 무조건 빠르고, TCP는 무조건 느리다 라고 생각하는데, 정확히 말하면 UDP가 빠를 수 있는 조건이 있고, TCP가 오히려 더 빠를 수도 있는 경우도 있음
    
    ### UDP가 **보통** 빠르다고 하는 이유
    
    | 이유 | 설명 |
    | --- | --- |
    | ❌ 연결 설정 없음 | TCP처럼 3-way handshake 필요 없음 |
    | ❌ 확인/재전송 없음 | 수신 확인도 안 하고, 재전송도 안 함 |
    | ❌ 흐름 제어 없음 | 그냥 막 던짐 |
    | ✅ 헤더가 가볍다 | TCP보다 프로토콜 오버헤드가 적음 |
    
    **→ 게임, 실시간 영상 스트리밍, 음성 채팅** 같은 데에서는 조금 데이터 유실돼도 되니까 **"최대한 빠르게!"** 가 필요한 경우 UDP를 사용.
    
    ### 하지만 실제로 “항상: UDP가 빠르진 않음
    
    UDP는 “빠르게 보내기만”할 뿐, 받는 쪽에서 순서 보장도 없고, 에러 처리도 없음 → 개발자가 집접 처리해야 함(이게 비용!)
    
    → 속도와 실시간성이 더 중요하고, 신뢰성은 덜 중요할 때 사용
    
    ### TCP의 기능
    
    | TCP의 기능 | 설명 |
    | --- | --- |
    | **신뢰성 (Reliability)** | 패킷이 순서대로 잘 도착했는지 확인하고, 안 오면 재전송 |
    | **재전송 (Retransmission)** | 수신자가 "이거 못 받았어!" 하면 다시 보내줌 |
    | **흐름 제어 (Flow Control)** | 수신자 버퍼가 넘치지 않도록 전송 속도 조절 (윈도우 크기) |
    | **혼잡 제어 (Congestion Control)** | 네트워크 혼잡 상황 감지 시 자동으로 속도 낮춤 |
    | **세그먼트 처리 (Segmentation)** | 큰 데이터를 쪼개고, 나중에 다시 조립 (MTU보다 큰 데이터도 전송 가능) |
    | **순서 보장** | 패킷 번호로 순서 확인해서 순서대로 조립 |
    | **에러 체크** | 체크섬으로 데이터 오류 검출 |
    
    ### 예시 1 : 대용량 동영상 실시간 스트리밍(한쪽 방향)
    
    - UDP가 유리
    - 조금 손실돼도 괜찮고, 지연이 없어야 함
    
    ### 예시 2: 하나의  100MB 파일을 정확히 보내야 함
    
    - TCP가 유리
    - 데이터 유실이 없어야 하고, 개발자가 별도 재전송 처리 안 해도 됨
    - TCP는 운영체제가 내부적으로 최적 전송 처리 해줘서 실제로 더 빠를 수 있음
    
    ### 정리
    
    | 상황 | 유리한 프로토콜 | 이유 |
    | --- | --- | --- |
    | 실시간 스트리밍, VoIP | UDP | 지연이 적고 빠름, 유실 허용 |
    | 파일 전송, 웹 요청 | TCP | 신뢰성 중요, 자동 재전송 |
    | 단건 대용량 전송 | TCP 가능성 높음 | 운영체제의 전송 최적화 덕분 |
    
    진짜로 테스트를 하면
    
    - UDP는 개발자가 직접 재전송, 순서관리, 유실처리 해야 해서, 구현이 잘못되면 느리고 불안정해질 수 있음
    - TCP는 이런 걸 자동으로 처리해줘서 일정 수준 이상은 보장된 품질과 속도가 나옴
    

 **TCP**는 데이터를 전송하기 전에 **먼저 상대편과 연결을 한 후에 데이터를 전송**하며 잘 전송되었는지 확인하고, 전송에 실패했다면 해당 데이터를 재전송하기 때문에 신뢰 있는 데이터의 전송이 요구되는 통신에 적합하다. 예를 들어 파일을 주고받는데 적합하다.

**UDP**는 상**대편과 연결하지 않고 데이터를 전송**하며, 데이터를 전송하지만 데이터가 바르게 수신되었는지 확인하지 않기 때문에 데이터가 전송되었는지 확인할 길이 없다. 또한 데이터를 보낸 순서대로 수신한다는 보장이 없다. 대신 이러한 확인과정이 필요하지 않기 때문에 TCP보다 빠른 전송이 가능하다. 게임이나 동영상의 데이터를 전송하는 경우와 같이 데이터가 중간에 손실되어 좀 끊기더라도 빠른 전송이 필요할 때 적합하다. 이때 전송 순서가 바뀌어 늦게 도착한 데이터는 무시하면 된다.

---

## TCP 소켓 프로그래밍

TCP 소켓 프로그래밍은 클라이언트와 서버간의 일대일 통신이다.

먼저 서버 프로그램이 실행되어 클라이언트 프로그램의 연결요청을 기다리고 있어야 한다.

- 서버 프로그램과 클라이언트 프로그램간의 통신과정
    1. 서버 프로그램에서는 서버소켓을 사용해서 서버 컴퓨터의 특정 포트에서 클라이언트의 연결요청을 처리할 준비를 한다.
    2. 클라이언트 프로그램은 접속할 서버의 IP주소와 포트 정보를 가지고 소켓을 생성해서 서버에 연결을 요청한다.
    3. 서버소켓은 클라이언트의 연결요청을 받으면 서버에 새로운 소켓을 생성해서 클라이언트의 소켓과 연결되도록 한다.
    4. 이제 클라이언트의 소켓과 새로 생성된 서버의 소켓은 서버소켓과 관계없이 일대일 통신을 한다.
    

서버소켓(serverSocket)은 포트와 결합(bind)되어 포트를 통해 원격 사용자의 연결요청을 기다리다가 연결요청이 올 때마다 새로운 소켓을 생성하여 상대편 소켓과 통신할 수 있도록 연결한다. 여기까지가 서버소켓의 역할이고, 실제적인 데이터 통신은 서버소켓과 관계없이 소켓과 소켓 간에 이루어진다.

- 서버소켓은 소켓간의 연결만 처리하고 실제 데이터는 소켓들끼리 서로 주고받는다.

여러 개의 소켓이 하나의 포트를 공유해서 사용할 수 있지만, 서버소켓은 다르다. 서버소켓은 포트를 독점한다. 만일 한 포트를 둘 이상의 서버소켓과 연결하는 것이 가능하다면 클라이언트 프로그램이 어떤 서버소켓과 연결되어야 하는지 알 수 없다.

- 프로토콜이 다르면 같은 포트를 공유할 수는 있지만(포트는 같아도 클라이언트 프로그램이 사용하는 프로토콜로 어떤 서버소켓과 연결되어야하는지 구별할 수 있음), 그래도 가능하면 하나의 포트는 하나의 서버소켓만 사용하도록 하는것이 바람직하다.

소켓들이 데이터를 주고 받는 연결통로는 바로 입출력스트림이다.

소켓은 두 개의 스트림, 입력스트림과 출력스트림을 가지고 있으며, 이 스트림들은 연결된 상대편 소켓의 스트림들과 교차연결된다.

![image](https://github.com/user-attachments/assets/7999397b-111b-49c0-86a1-0d125e8077f2)

자바에서는 TCP를 이용한 소켓프로그래밍을 위해 Socket과 ServerSocket 클래스를 제공하며 다음과 같은 특징을 갖는다.

- Socket : 프로세스간의 통신을 담당하며, InputStream과 OutputStream을 가지고 있다. 이 두 스트림을 통해 프로세스간의 통신(입출력)이 이루어 진다.
- ServerSocket - 포트와 연결(bind)되어 외부의 연결요청을 기다리다 연결요청이 들어오면 Socket을 생성해서 소켓과 소켓간의 통신이 이루어지도록 한다. 한 포트에 하나의 ServerSocket만 연결할 수 있다.

- 간단한 TCP/IP서버 구현 예시
    
    이 예제는 간단한 TCP/IP 서버를 구현한 것이다. 이 예제를 실행하면 서버소켓이 7777번 포트에서 클라이언트 프로그램의 연결요청을 기다린다. 클라이언트의 요청이 올 때까지 진행을 멈추고 계속 기다린다 .그러다가 클라이언트 프로그램이 서버에 연결을 요청하면, 서버소켓은 새로은 소켓을 생성하여 클라이언트 프로그램의 소켓(원격소켓)과 연결한다.
    
    새로 생성된 소켓은 "[Notice] Test Message from Server." 라는 데이터를 원격소켓에 전송하고 연결을 종료한다. 그리고 서버소켓은 다시 클라이언트 프로그램의 요청을 기다린다.
    
    클라이언트 프로그램의 요청을 지속적으로 처리하기 위해 무한반복문을 사용했기 때문에 서버 프로그램을 종료시키려면 Ctrl+C를 눌러서 강제종료 시켜야 한다.
    
    ```java
    import java.net.*;
    import java.io.*;
    import java.util.Data;
    import java.text.SimpleDateFormat;
    
    public class TcpIpServer {
       public static void main(String[] args) {
           ServerSocket serverSocket = null;
           
           try {
               // 서버소켓을 생성하여 7777번 포트와 결합(bind) 시킨다.
               serverSocket = new ServerSocket(7777);
               System.out.println(getTime() + " 서버가 준비되었습니다.");
           } catch (IOException e) {
               e.printStackTrace();
           }
           
           while(true) {
               try {
                   System.out.println(getTime() + "연결요청을 기다립니다.");
                   // 서버소켓은 클라이언트의 연결요청이 올 때까지 실행을 멈추고 계속 기다린다.
                   // 클라이언트의 연결요청이 오면 클라이언트 소켓과 통신할 새로운 소켓을 생성한다.
                   Socket socket = serverSocket.accept();
                   System.out.println(getTime() + socket.getInetAddress() + " 로부터 연결요청이 들어왔습니다.");
                   
                   // 소켓의 출력스트림을 얻는다.
                   OutputStream out = socket.getOutputStream();
                   DataOutputStream dos = new DataOutputStream(out);
                   
                   // 원격소켓에 데이터를 보낸다.
                   dos.writeUTF("[Notice] Test Message from Server.");
                   System.out.println(getTime() + " 데이터를 전송했습니다.");
                   
                   // 스트림과 소켓을 닫아준다.
                   dos.close();
                   socket.close();
               } catch (IOException e) {
                   e.printStackTrace();
               }
           }
       }
       // 현재시간을 문자열로 반환하는 함수
        static String getTime() {
           SimpleDataFormat f = new SimpleDataFormat("[hh:mm:ss]");
           return f.format(new Date());
        }
    ```
    
- TCP/IP 서버와 통신하기 위한 클라이언트 프로그램 예시
    
    이 예제는 이전 예제인 TCP/IP 서버(TcpIpServer.java)와 통신하기 위한 클라이언트 프로그램이다. 연결하고자 하는 서버의 IP와 포트번호를 가지고 소켓을 생성하면 자동적으로 서버에 연결요청을 하게 된다.
    
    서버프로그램이 실행되고 있지 않거나 서버의 전원이 꺼져있어서 서버와 연결을 실패하면 ConnectException이 발생한다.
    
    서버와 연결되면 소켓의 입력스트림을 얻어서 서버가 전송한 데이터를 읽을 수 있다.
    
    그리고 서버와의 작업이 끝나면 소켓과 스트림을 닫아야 한다.
    
    ```java
    import java.net.*;
    import java.io.*;
    
    public class TcpIpClient {
       public static void main(String[] args) {
           try {
               String serverIp = "127.0.0.1";
    
               System.out.println("서버에 연결중입니다. 서버IP : " + serverIp);
               // 소켓을 생성하여 연결을 요청한다.
               Socket socket = new Socket(serverIp, 7777);
               
               // 소켓의 입력스트림을 얻는다.
               InputStream in = socket.getInputStream();
               DataInputStream dis = new DataInputStream(in);
               
               // 소켓으로부터 받은 데이터를 출력한다.
               System.out.println("서버로부터 받은 메시지 : " + dis.readUTF());
               System.out.println("연결을 종료합니다.");
               
               // 스트림과 소켓을 닫는다.
               dis.close();
               socket.close();
               System.out.println("연결이 종료되었습니다.")
           } catch (ConnectException ce) {
               ce.printStackTrace();
           } catch (IOException ie) {
               ie.printStackTrace();
           } catch (Exception e) {
               e.printStackTrace();
           }
       }
    }
    ```
    

---

# 3. 멀티스레드 서버

지금까지 예시로 만든 TCP  서버는 단일 스레드 구조

1. `ServerSocket`을 만들어서 **특정 포트**에서 대기
2. 클라이언트가 접속하면 `accept()`로 **연결 수락**
3. **`Socket`을 통해** 클라이언트와 1:1 통신
4. 데이터 송수신
5. 종료

```java
while (true) {
    Socket socket = serverSocket.accept(); // 연결 수락
    // 통신 처리 (메인 스레드가 직접 함)
    socket.close();
}

```

- 클라이언트가 한 명 접속 중이면 서버는 그걸 처리하느다 다른 클라이언트를 못 받음 → 클라이언트 A를 처리하는 동안 B가 연결해도 **대기**
- **지연, 병목, 동시접속 불가 → 순차적으로 한 명씩만 처리 가능**

---

## 멀티스레드 구조

> 클라이언트 한 명 접속 → 해당 처리를 전담하는 새로운 스레드 생성
> 
> 
> → 서버는 계속 다음 접속을 받아들일 수 있음!
> 
즉, 서버가 포트를 열고 클라이언트 연결을 기다리며, 클라이언트가 접속하면 **새로운 스레드를 생성해서 독립적으로 통신을 처리하는 서버 구조**

- **성능과 동시성 확보 가능**
- 실무에서 기본적으로 쓰이는 구조 (채팅, 게임, 웹 서버 등)

```java
while (true) {
    Socket socket = serverSocket.accept();       // 연결 수락
    new ClientHandler(socket).start();           // 새로운 스레드 시작
}

```

---

## 멀티스레드 TCP 서버의 실제 동작 흐름

```
[서버 실행]
  ↓
[서버 포트 열기 (예: 7777)]
  ↓
[클라이언트 A 연결] → 서버는 Socket 생성 + 스레드 A 실행
[클라이언트 B 연결] → 서버는 Socket 생성 + 스레드 B 실행
[클라이언트 C 연결] → 서버는 Socket 생성 + 스레드 C 실행

```

> 동시에 여러 클라이언트와 통신 가능하고,
> 
> 
> 각 스레드는 **자신만의 소켓으로 독립적으로 처리**함
> 

---
