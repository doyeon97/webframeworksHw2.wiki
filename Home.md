웹페이지 접속시에 custom login form 화면(login.jsp)이 나타난다. db에 저장한 사용자 계정 정보를 이용해 인증이 이루어지고 인증이 완료되면 home.jsp가 나타나 하이퍼 링크를 누르면 subject controller가 일을 수행한다.

학기별 이수 학점 조회(checkcredit.jsp) 메뉴에서는 db에 입력한 교과목을 읽어 년도, 학기 별로 분리하였다. CreditsPerSemester 클래스는 년도, 학기, 해당 학기의 이수 학점을 멤버로 가지고 checkcredit.jsp에서 이 객체를 출력한다. 상세보기(checkcreditsPerSemester.jsp)를 누르면 해당 년도와 학기의 교과목들이 출력된다.

수강 신청하기(signupclasses.jsp) 메뉴에서는 2019년 신청할 교과목을 입력해 db에 저장한다.

수강 신청 조회(checkclasses.jsp) 메뉴에서는 신청 내역을 조회한다.