<%@ page language="java" contentType="text/html; charset=UTF-8"
   pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
   boolean같은걸로 폼 활성화/비활성화 상태 설정하고
   <%
   String formOpen = (String)request.getAttribute("formOpenId");
   List<어쩌구VO> list = (List<어쩌구VO>) request.getAttribute("list");
   //for문으로 리스트 출력 가정
   for(어쩌구VO x: list){
if (formOpenId.equals(x.getId())) {
%>
   <!-- 폼 형태(수정) -->
   <form action="/컨트롤러주소" method="post">
      <input type="hidden" name="formOpen" value="close">
      <input name="editName">
      <input name="editCompany">
      <input name="editPrice">
      <button type="submit">수정하기</button>
   </form>
   <%
   } else {
   %>
   <!-- 목록 형태 -->
   <form action="/컨트롤러주소" method="post">
      <input type="hidden" name="formOpenId" value="<%=x.getId()%>"> <!-- 수정 버튼을 누르면 이동 -->
      1.<%=x.getName() %>  . . 어쩌구
      <button type="submit">수정</button>
   </form>
   <form action="/삭제컨트롤러" method="post">
      <input type="hidden" name="id" value="<%=x.getId() %>"      
      <button type="submit">삭제</button>
   </form>
   
   <%
   }
   }
   %>
</body>
</html>