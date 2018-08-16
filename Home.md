Welcome to the study wiki!
1. JSP에서 자바 사용하기(그리고 이를 피해야 하는 경우)
	- JSP에서 임시적 변수 사용
	- JSP에서 자바를 사용하지 말아야 하는 이유
	--> 1. JSP페이지에서 프리젠테이션 로직과 비즈니스 로직을 모두 포함하기 때문에 JSP페이지가 너무 복잡해 진다.
		2. 프리젠테이션 로직과 비즈니스 로직이 혼재되어 있기 때문에 개발자와 디자이너의 분리된 작업이 어려워진다.
		3. JSP페이지의 코드가 복작해 짐으로 인해 유지보수 하기 어려워진다.
	2. 서블릿과 JSP의 결합
	- 배포 설명자(DD, web.xml)에서 JSP 프로퍼티 구성
	--> web.xml 에서 설정하는 기본적인 내용 및 관련 내용 설명
		display-name
		session-config
			session-timeout
			cookie-config
		context-param
		filter
		filter-mapping
		listener
		servlet
		servlet-mapping
		resource-ref
		error-page
		welcome-file-list
		security-constraint
			display-name
			web-resource-collection
			web-resource-name
			auth-constraint		
	- 서블릿에서 JSP로 요청 전달
	--> 1. RequestMapping 이용한 방법( 이 방법은 ajax 가 함께 사용되어야 함? )
		2. getServletContext().getDispatcher() 이용한 방법
	- JSPX 에 대한 소개
	--> SPX는 Java web RAD framework이다.
		JSPX는 자바 rich interactive web application 개발을 쉽게하기 위해서
		2008년도에 자바 커뮤니티인 java.net에서 소개가 되었다.
		JSPX는 초기에는 web form과 같은 매우 제한적이였지만 JSPX-bay로
		프로젝트가 옮겨지면서 지원하는 것이 점차 많아지게 되었다. 
		
		JSPX의 구조는 다음과 같다.
		Http Request 요청이 들어오면 Java Servlet이 URL 패턴에 해당되는 RequestHandler에게
		요청을 넘겨서 Cache가 있으면 Cache된 컨트롤러를 사용하고 아니면 Page Controller과
		Page Model Composer 를 이용해서 jspx와 조합해서 사용자 코드를 결합해서 
		Http Response를 반환해주는 구조를 가지고 있다.
		
		그 외 내용은 홈페이지 참고

JSP 에서 자바 사용 피해야 하는 이유
-> View의 로직은 최소한으로 하시고 가능하면 JSTL로 처리가 다 될 수 있도록 컨트롤러 단에서 데이터를 만들어 내려주는 것이 좋습니다.
Java Code는 Unit Test를 만들 수 있지만, View에 들어간 로직은 테스트하기가 어렵고, UI 개발자들과의 협업을 방해합니다.
또한 유지보수가 어려움