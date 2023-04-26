## - 구성 

  <br>
  
  > 본 API는 Kobis 영화 진흥위원회의 API를 사용하였습니다.
  > ## 🔗 [Kobis 영화 진흥위원회](https://www.kobis.or.kr/kobisopenapi/homepg/main/main.do)

  <br>

  | 서버단 | View단 |
  | --- | --- |
  | <img src="https://user-images.githubusercontent.com/116870719/234577859-356fbac4-9f8c-4459-8151-0e26907144c5.png"/> | <img src="https://user-images.githubusercontent.com/116870719/234578591-618ac4d1-cb6f-44da-907a-7d7d2677ecbe.png"/>    |

  - :label: 영화(Kobis API) API는 DB 테이블이 없습니다. 

## - API 접속 
  - :label: **일간박스오피스 조회, HttpURLConnection** : 영화 API에서 제공하는 URL을 HttpURLConnection 클래스로 접근하여 데이터 추출 <br>
    > ***URL*** : searchDailyBoxOfficeList.json?key={keyvalue}&_targetDt={yyyyMMdd}_

      ```java
       //    searchDailyBoxOfficeList 일간 박스오피스 출력
       public static String getMovieDataWithSelectedDateBoxOffice(String targetDateTime) throws IOException {
        String myKeyNum = "d5ed5c2a608d3ca08ee86c8fae2ce639";

          StringBuilder urlBuilder = new StringBuilder("http://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json"); /*URL*/
        urlBuilder.append("?" + URLEncoder.encode("key", "UTF-8") + "=" + myKeyNum); /*Service Key*/
        urlBuilder.append("&" + URLEncoder.encode("targetDt", "UTF-8") + "=" + targetDateTime);

          URL url = new URL(urlBuilder.toString());
          HttpURLConnection conn = (HttpURLConnection) url.openConnection();
          conn.setRequestMethod("GET");
          conn.setRequestProperty("Content-type", "application/json");
          System.out.println("Response code: " + conn.getResponseCode());
          BufferedReader rd;
          if (conn.getResponseCode() >= 200 && conn.getResponseCode() <= 300) {
              rd = new BufferedReader(new InputStreamReader(conn.getInputStream()));
          } else {
              rd = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
          }
          StringBuilder sb = new StringBuilder();
          String line;
         while ((line = rd.readLine()) != null) {
              sb.append(line);
          }
          rd.close();
           conn.disconnect();
          return sb.toString();
       }
      ```
  - 🎥 **금주 및 차주 개봉작 조회** : 금주 및 차주 개봉작을 조회하는 기능 _customized_. 해당 기능은 50개의 영화를 전체 조회(searchMovieList)하는 것이 선행되어야 합니다. <br> 
    > ***URL*** : searchMovieList.json?key={key value}&_openStartDt=2023&openEndDt=2023_&itemPerPage=50
    ```java
    //    금주 및 차주 개봉작 조회
    public static String getComingSoonMovies() throws IOException {
        String myKeyNum = "d5ed5c2a608d3ca08ee86c8fae2ce639";
        String currentYear = "2023";

        StringBuilder urlBuilder = new StringBuilder("http://www.kobis.or.kr/kobisopenapi/webservice/rest/movie/searchMovieList.json"); /*URL*/
        urlBuilder.append("?" + URLEncoder.encode("key", "UTF-8") + "=" + myKeyNum); /*Service Key*/
        urlBuilder.append("&" + URLEncoder.encode("openStartDt", "UTF-8") + "=" + currentYear);
        urlBuilder.append("&" + URLEncoder.encode("openEndDt", "UTF-8") + "=" + currentYear);
        urlBuilder.append("&" + URLEncoder.encode("itemPerPage", "UTF-8") + "=50");

    //  <--- 이하 동문(일일 박스오피스 코드와 동일) --->

    ```


## - JSON 처리
  - 🏷️ **ObjectMapper** : 영화 API에 접속하여 받은 데이터를 ObjectMapper 클래스를 이용해, DTO의 필드로 연결
  ```java
      //    Movie API로 출력된 dailyBoxOffice의 String을 Java 객체로 변환
    public static DailyBoxOfficeListContainer returnDailyMovieBoxOfficeList(String movieAPIResult) throws  JsonProcessingException {
        ObjectMapper movieObjectMapper = new ObjectMapper();
        DailyBoxOfficeListContainer movieResponse = movieObjectMapper.readValue(movieAPIResult,  DailyBoxOfficeListContainer.class);

        return movieResponse;
    }
  ```
  - ❗ 영화(Kobis) API에서 제공하는 응답 구조에 따라, DTO 필드 구성 <br>
   <img width="500px" src="https://user-images.githubusercontent.com/116870719/234595496-cd66dae4-5ae5-4849-8cc2-49f9e7b32c94.png"/>

## - 금주 및 차주 개봉예정 영화(_customized_) Service단 [-코드보기](https://github.com/ckdtls1124/Groupware_Project/wiki/Chatbot(with-%EC%98%81%ED%99%94(Kobis)-API)#--service%EB%8B%A8)
  - :label: **``` WeekFields.ISO.weekOfYear() ```** : WeekFields 클래스의 ISO 필드 weekOfYear() 메소드로 금주 및 차주를 개봉일자와 비교


## - View 
  - 🏷️ : DTO에 선언된 필드명을 적절하게 사용하여, 필요한 내용을 Thymeleaf (template engine)을 이용하여 출력
 