* Big Picture

1. URL(.jsp) 접속 
2. 화면 프레임 고정(.../call/admin/main.jspx?cmd=main) 
3. 메뉴클릭 후 관련 페이지로 이동하지만 메인url은 (.../call/admin/main.jspx?cmd=main)로 고정 
4. 실제 페이지 확인 우클-'view frame source'
  - e.g.) view-source:http://localhost:8080/mngr/webchat/webChat.jspx?cmd=monitor
5. webChat.jspx에서 monitor 실행시, 보여지는 페이지는 view.setViewPage(MONITORING_PAGE); 
  - 경로는 private final String MONITORING_PAGE = "/hong/_hong_main.jsp"; 확인