👮 PoliceOffice Groupware 📂 Wiki
===================================
 ## 01 소개

'일석이조 지구대 관리자 페이지'는 지구대 및 경찰서에서 사용 가능한 그룹웨어 입니다.
<br>
본 Wiki에서는 제가 담당한 기능에 대해서 자세한 설명을 드리도록 하겠습니다.


 ## 02 목차

+ Business Logic & DB
  + [Business Logic](https://github.com/ckdtls1124/Groupware_Project/wiki/Business-Logic-&-DB#business-logic)
  + [DB 구성](https://github.com/ckdtls1124/Groupware_Project/wiki/Business-Logic-&-DB#db-%EA%B5%AC%EC%84%B1)

+ [결재문서](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD) 
  + [구성](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#01-%EA%B5%AC%EC%84%B1)
  + [결재문서](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EA%B2%B0%EC%9E%AC%EB%AC%B8%EC%84%9C)
    + [선행 조건](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%84%A0%ED%96%89-%EC%A1%B0%EA%B1%B4)
    + [작성(create)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%9E%91%EC%84%B1create)
    + [수정(update)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%88%98%EC%A0%95update)
    + [조회(read) : 결재문서 송신함](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%A1%B0%ED%9A%8Cread--%EA%B2%B0%EC%9E%AC%EB%AC%B8%EC%84%9C-%EC%86%A1%EC%8B%A0%ED%95%A8)
    + [조회(read) : 결재문서 수신함](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%A1%B0%ED%9A%8Cread--%EA%B2%B0%EC%9E%AC%EB%AC%B8%EC%84%9C-%EC%88%98%EC%8B%A0%ED%95%A8)
    + [삭제(delete)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%82%AD%EC%A0%9Cdelete)
  + [결재선](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EA%B2%B0%EC%9E%AC%EC%84%A0)
    + [선행 조건](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%84%A0%ED%96%89-%EC%A1%B0%EA%B1%B4-1)
    + [생성(create)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%83%9D%EC%84%B1create)
    + [수정(update)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%88%98%EC%A0%95update-1)
    + [결재자의 (승인/반려) 처리](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EA%B2%B0%EC%9E%AC%EC%9E%90%EC%9D%98-%EC%8A%B9%EC%9D%B8%EB%B0%98%EB%A0%A4-%EC%B2%98%EB%A6%AC)
    + [삭제(delete)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%82%AD%EC%A0%9Cdelete-1)
  + [첨부 파일](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%B2%A8%EB%B6%80-%ED%8C%8C%EC%9D%BC)
    + [선행 조건](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%84%A0%ED%96%89-%EC%A1%B0%EA%B1%B4-2)
    + [첨부(create)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%B2%A8%EB%B6%80create)
    + [첨부파일 다운로드](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%B2%A8%EB%B6%80%ED%8C%8C%EC%9D%BC-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)
    + [조회(read)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%A1%B0%ED%9A%8Cread)
    + [수정(update) 및 삭제(delete)](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%88%98%EC%A0%95update-%EB%B0%8F-%EC%82%AD%EC%A0%9Cdelete)
  + [View](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#view)
    + [페이지 구분](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%ED%8E%98%EC%9D%B4%EC%A7%80-%EA%B5%AC%EB%B6%84)

+ [영화 API(Kobis API)](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API))
  + [구성](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API)#--%EA%B5%AC%EC%84%B1)
  + [API 접속](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API)#--api-%EC%A0%91%EC%86%8D)
  + [JSON 처리](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API)#--json-%EC%B2%98%EB%A6%AC)
  + [금주 및 차주 개봉예정 영화 customized ](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API)#--%EA%B8%88%EC%A3%BC-%EB%B0%8F-%EC%B0%A8%EC%A3%BC-%EA%B0%9C%EB%B4%89%EC%98%88%EC%A0%95-%EC%98%81%ED%99%94customized-service%EB%8B%A8--%EC%BD%94%EB%93%9C%EB%B3%B4%EA%B8%B0)
  + [View](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API)#--view)

+ [Chatbot_with 영화(Kobis) API](https://github.com/ckdtls1124/Groupware_Project/wiki/Chatbot_with-%EC%98%81%ED%99%94(Kobis)-API)
  + [구성](https://github.com/ckdtls1124/Groupware_Project/wiki/Chatbot(with-%EC%98%81%ED%99%94(Kobis)-API)#--%EA%B5%AC%EC%84%B1)
  + [Komoran API](https://github.com/ckdtls1124/Groupware_Project/wiki/Movie-API(Kobist-API)#-kobis-%EC%98%81%ED%99%94-%EC%A7%84%ED%9D%A5%EC%9C%84%EC%9B%90%ED%9A%8C)
  + [Service단](https://github.com/ckdtls1124/Groupware_Project/wiki/Chatbot(with-%EC%98%81%ED%99%94(Kobis)-API)#--service%EB%8B%A8)
  + [View](https://github.com/ckdtls1124/Groupware_Project/wiki/Chatbot(with-%EC%98%81%ED%99%94(Kobis)-API)#--view)

