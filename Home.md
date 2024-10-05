# Coduo CompilerServer


## 소개
> Coduo CompilerServer 프로젝트는 사용자가 실시간으로 코드를 실행하고 그 결과를 확인할 수 있는 서버입니다. 이 프로젝트의 목표는 여러 언어와 버전의 코드를 지원하며, 확장성을 고려한 설계입니다.


## 기능
<img width="746" alt="1차 목표" src="https://github.com/user-attachments/assets/8795975e-674d-4174-8162-adf7a5fd6ff5">

### 1차 기능 (실행결과 제공)

* **목표**: 클라이언트로부터 코드를 전송받아 실행하고, 결과를 응답으로 반환합니다.
  * 클라이언트는 **언어 + 버전 + 코드** 정보를 서버로 전송합니다.
  * 서버는 해당 언어와 버전에 맞는 컴파일러/인터프리터를 통해 코드를 실행하고, **종료 여부 + 실행 결과 or 에러 메시지**를 응답합니다.

### 2차 기능 (연결된 실행 상태 유지)
<img width="745" alt="2차 목표" src="https://github.com/user-attachments/assets/760df286-62ab-4898-bf24-8ed0f70ff184">

* **목표**: 프로그램 종료 전까지 서버와 클라이언트가 연결을 유지할 수 있는 기능을 추가합니다.
  * 프로그램이 추가 입력을 요구할 때, 클라이언트와 서버 간에 연결된 상태로 계속 요청과 응답을 주고받을 수 있도록 합니다.
  * 프로그램이 종료되면 연결을 해제합니다.



## API 설계

1. **코드 실행 API** (HTTP 통신)
   * 사용자가 코드 실행 요청을 보내면 서버에서 해당 코드를 실행합니다.
2. **실행 결과 확인 API** (HTTP 통신)
   * 클라이언트는 특정 세션의 실행 상태를 주기적으로 확인합니다.
   * 실행이 완료된 경우 결과를 클라이언트에게 반환합니다.
3. **입출력 응답 API** (WebSocket or 다른 방법, 미정)
   * 프로그램 실행 중 추가 입력이 필요한 경우 클라이언트와 서버가 연결된 상태로 입력을 주고받습니다.
   
HTTP는 기본적으로 요청-응답의 형태라서 input이 필요한 코드의 경우, 프로그램이 사용자 입력을 기다리는 동안 계속 대기할 수밖에 없습니다.

C++의 cin과 같이 프로그램이 사용자 입력을 기다리는 동안 HTTP 요청에 대한 응답을 반환하지 못하는 상황을 해결하기 위해, 코드 실행과 상태 확인을 분리하였습니다.


## 고려사항

* **Scale-out 대비**
  * 추후 서버 확장을 대비해 메모리 기반 세션 데이터를 Redis로 이전할 수 있도록 설계
  * 현재는 **메모리 기반 세션 관리** 사용 예정이며, 이후 Redis를 통한 세션 공유로 확장 가능
* **코드 실행 방식의 유연성**
  * 코드를 실행하는 객체는 Process, Thread, Docker Container로 다양한 형태로 구현 가능하며, 초기에는 **프로세스 생성 방식** 구현 예정
  * Jenkins ? 태성형의 조언 -> 공부해보기


## 초기 인터페이스

### CodeExecutor 인터페이스
- CodeExecutor는 주어진 언어와 버전의 코드를 실행하는 역할을 담당합니다.

```java
public interface CodeExecutor {
    ExecutionResult execute(String language, String version, String code);
}
```
* **구현체**: ProcessCodeExecutor
  * thread, Docker 등으로 확장 계획



### LanguageExecutor 인터페이스
- LanguageExecutor는 특정 언어와 버전으로 코드를 실행하는 역할을 합니다. 새로운 언어를 지원하려면 이 인터페이스를 구현하면 됩니다.
- CodeExecutor 구현체에서 사용

```java
public interface LanguageExecutor {
    ExecutionResult execute(String version, String code);
    boolean supports(String language, String version);
}
```
* **구현체**: JavaScriptExecutor
  * 언어, 버전에 따라서 확장 가능


### SessionManager 인터페이스
- 세션 관리를 담당하는 인터페이스로, 사용자 식별을 위해 사용됩니다.

```java
public interface SessionManager {
    void createSession(String sessionId);
    Map<String, Object> getSession(String sessionId);
    void removeSession(String sessionId);
}
```

* **구현체**: InMemorySessionManager
  * 이후 Redis 기반의 세션 관리로 확장하여 서버 확장성을 확보할 계획



### 4.SessionIdGenerator 인터페이스
- 세션 ID를 생성하는 역할을 담당

```java
public interface SessionIdGenerator {
    String generateSessionId();
}
```
* **구현체**: UUIDSessionIdGenerator
  




