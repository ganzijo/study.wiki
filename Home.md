## 1. JSP에서 자바 사용하기
### JSP에서 임시적 변수 사용
내용
### JSP에서 자바를 사용하지 말아야 하는 이유
1) JSP페이지에서 프리젠테이션 로직과 비즈니스 로직을 모두 포함하기 때문에 JSP페이지가 너무 복잡해 진다.
2) 프리젠테이션 로직과 비즈니스 로직이 혼재되어 있기 때문에 개발자와 디자이너의 분리된 작업이 어려워진다.
3) JSP페이지의 코드가 복잡해져 유지보수 하기 어려워진다.

## 2. Servlet과 JSP의 결합
### 배포 서술자(DD, web.xml)
배포 서술자 : Servlet 과 JSP를 어떻게 실행하느냐에 관한 많은 정보 포함한다.
사용시 이점 : 
1) 이미 테스트 된 소스 코드에 대한 수정 최소화
2) 소스 코드가 없더라도, 애플리케이션을 목적에 맞게 수정 가능
3) 코드 변경이나 컴파일을 다시 하지 않아도 서버 자원(Ex. 데이터베이스 연결)을 바꿀 수 있음
4) 접근 제어 목록(ACL, Access Control List), 보안 역할(Security Role)과 같은 보안에 관련된 업무도 쉽게 관리
5) 프로그래머가 아닌 사람이 웹 애플리케이션을 배포하고 설정을 수정할 수 있음
### web.xml 프로퍼티 구성
- display-name : GUI 툴이 웹 애플리케이션을 표시하기 위해 사용하는 이름
- session-config : 일정 시간동안 session으로 접근이 없을경우 서버가 메모리 절약을 위해 사용하지 않는 메모리를 삭제
  -session-timeout : session 유지 시간
  -cookie-config : 
- context-param : 웹 애플리케이션의 초기화 파라미터를 선언하는데 사용
- filter : Servlet 이나 JSP 페이지로 들어오는 요청정보를 사전에 걸러내는 기능
- filter-mapping : filter를 지정했을 경우, filter-mapping을 이용하여 하나 이상의 Servlet과 연결함
- listener : session이나 Servlet Context가 생성 또는 수정, 소멸 되는 것을 알려주는 이벤트 리스너
- servlet : 내부에서만 사용하는 이름과 완전한(패키지 이름까지 포함하여) 클래스명과 서로 매핑
- servlet-mapping : 내부에서 사용하는 이름과 URL 이름을 서로 매핑
- resource-ref : 외부에서 참조할 자원을 선언할 때 사용
- error-page : Http 상태코드가 반환되거나 예외가 발생했을 때 그 내용을 출력하는 페이지
- welcome-file-list : Url이 파일명이 아닌 디렉토리명으로 받았을 경우 기본적으로 불러올 파일명을 지정하는데 사용
- security-constraint : 특정 Url이 보호하도록 지정하는 역할(Login-config와 연결하여 사용)
------------- 추가 내용 <<<<
## Servlet에서 JSP로 요청 전달
1) RequestMapping 이용한 방법
Ex.) Test.class
"
@RequestMapping(value="/sample/openBoardList.do")
public ModelAndView openBoardList(CommandMap commandMap) throws Exception{
    	ModelAndView mv = new ModelAndView("/board/boardList");
    	List<Map<String,Object>> list = sampleService.selectBoardList(commandMap.getMap());
    	mv.addObject("list", list);
    	return mv;
    }
"
Test.jsp
"
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  <title></title>
</head>
<body>
	<jsp:forward page="/sample/openBoardList.do"/>
</body>
</html>
"
2) ServletContext 이용한 방법
Request를 넘길 자원에 대한 경로를 인자로 설정하며, 반드시 절대경로인 (/) 만 사용 가능
Ex.) RequestDispatcher view = request.getServletContext().getRequestDispatcher("/example.jsp) 

3) ServletRequest 이용한 방법
Request를 넘길 자원에 대한 경로를 인자로 설정하며, 상대경로와 절대경로 모두 사용 가능
Ex.) RequestDispatcher view = request.getRequestDispatcher("example.jsp")

## JSPX 란 무엇인가?
JSPX는 자바 rich interactive web application 개발을 쉽게하기 위해서
2008년도에 자바 커뮤니티인 java.net에서 소개가 되었다.
JSPX는 초기에는 web form과 같은 매우 제한적이였지만 JSPX-bay로
프로젝트가 옮겨지면서 지원하는 것이 점차 많아지게 되었다. 
JSPX의 구조는 다음과 같다.
Http Request 요청이 들어오면 Java Servlet이 URL 패턴에 해당되는 RequestHandler에게
요청을 넘겨서 Cache가 있으면 Cache된 컨트롤러를 사용하고 아니면 Page Controller과
Page Model Composer 를 이용해서 jspx와 조합해서 사용자 코드를 결합해서 
Http Response를 반환해주는 구조를 가지고 있다.




** 참고 사이트 : http://diyall.tistory.com/603
