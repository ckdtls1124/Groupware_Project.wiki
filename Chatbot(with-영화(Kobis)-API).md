## - 구성
  | 서버단 | View단 |
  | --- | --- |
  | <img src="https://user-images.githubusercontent.com/116870719/234600023-536ffce6-4b70-40c5-9610-8d69cf117d89.png"/> | <img src="https://user-images.githubusercontent.com/116870719/234601001-7e01e991-0aab-41ab-90f6-386618efcf0b.png"/> |

  | DB |
  | --- |
  | <img src="https://user-images.githubusercontent.com/116870719/234747630-44518a21-81f2-4669-b15c-c5fa62c994c5.png" /> |



## - 🔗[Komoran API](https://docs.komoran.kr/)
  - 🏷️ **형태소 분석기** : 한국어 형태소 분석기
  - 본 API를 사용하여, Chatbot 기능 구현에 있어, 한국어를 분석하고 사용자의 요청에 알맞은 답변을 제시하도록 함.
  
  | 입출력 구문 |
  | --- |
  | <img src="https://user-images.githubusercontent.com/116870719/234746631-03b0cb7b-3c06-4cc7-bb1a-d2a933d4f31c.png"/> |


## - Service단
  - 🏷️ **일일 박스오피스**

    ```java
    // 일일 박스오피스 조회
    public DailyBoxOfficeListContainer findDailyBoxOfficeList(String dateAndTime) throws IOException {
        String dailyListString = MovieAPIExplorerJava.getMovieDataWithSelectedDateBoxOffice(dateAndTime);
        DailyBoxOfficeListContainer dailyListInResult = MovieAPIExplorerJava.returnDailyMovieBoxOfficeList(dailyListString);

        return dailyListInResult;
    }
    ```
  - 🏷️ **금주 및 차주 개봉영화 _customized_** : 금주 및 차주의 주차와 영화 개봉일의 주차를 비교하여 _같은 값_ 이면 출력 
    ```java
    // 금주 및 차주의 주차를 계산
    public int returnWeekNumBasedOnSubmittedDate(String term) {
        LocalDateTime toLocalDateTime = LocalDateTime.now();
        DateTimeFormatter dateFormatter = DateTimeFormatter.ofPattern("yyyyMMdd");
        String todayString = toLocalDateTime.format(dateFormatter);

        LocalDate today = this.stringDateTimeLocalDateTimeFormatter(todayString);
        int result = 0;
        if (term.contains("이번")) {
            result = returnTheWeekNumberOfCertainDate(today);
        } else if (term.contains("다음")) {
    //            '다음' 단어가 변수에 포함되어 있으면, '다음 주'로 인식하고, 현재 날짜에 7일을 더하여, 다음주를 잡는다.
            LocalDate nextWeek = today.plusDays(7);
            result = returnTheWeekNumberOfCertainDate(nextWeek);
        }

        return result;
    }
    ```
    ```java

    // 영화 개봉일을 'yyyyMMdd' 형식으로 변환 후, 특정 연도(2023)에서 주차를 계산 후, 금주(또는 차주)와 비교

    public int returnTheWeekNumberOfCertainDate(LocalDate today) {
        int weekOfYear = today.get(WeekFields.ISO.weekOfYear());
        return weekOfYear;
    }

    public LocalDate stringDateTimeLocalDateTimeFormatter(String stringLocalDateTime) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyyMMdd");
        LocalDate formattedLocalDateTime = LocalDate.parse(stringLocalDateTime, formatter);
        return formattedLocalDateTime;
    }

    public Map<String, String> listOfOpenDateOfEachMovie(ComingSoonMovieResultContainer result) {
        //        출력된 값 중에서, 영화 제목과 개봉일을 Map으로 변환
        Map<String, String> mapMovieNmOpenDt = new HashMap<>();
        for (ComingSoonMovieAllLists movieDetail : result.getMovieListResult().getMovieList()) {
            String eachMovieOpenDate = movieDetail.getOpenDt();
            String eachMovieNm = movieDetail.getMovieNm();

            ComingSoonMovieNmOpenDtContainer comingSoonMovieNmOpenDtContainer = new ComingSoonMovieNmOpenDtContainer(eachMovieOpenDate, eachMovieNm);
            mapMovieNmOpenDt.put(comingSoonMovieNmOpenDtContainer.getOpenDt(), comingSoonMovieNmOpenDtContainer.getMovieNm());
        }
        return mapMovieNmOpenDt;
    }
    ```


## - View
  - 🏷️ 자바스크립트에서 '이번 주', '다음 주', 'yyyyMMdd'을 구분
    ```javascript
    //전송버튼 클릭이되면 질문을 텍스트 화면에 표현
    function btnMsgSendClicked() {
    let question = document.querySelector('#question').value.trim();

    if (question == "" || question.length < 2) return;

    // 영화 API를 사용하여, 박스오피스 조회를 위해, yyyyMMdd 입력을 분류한다.
    if (!isNaN(question)) {
    sendMessageForMovieDailyBoxOffice(question);
    } 
    // 영화  API를 사용하여, 이번/다음 주 개봉 예정작을 보여주기 위해, '이번', '다음' 키워드를 분류한다.
    else if (question.includes("이번") || question.includes("다음")) {
    sendMessageForMovieComingSoon(question);
    } else {
    //그외 메세지 서버로 전달
    sendMessageForContact(question);
    }
    var message = inputTagString(question);
    showMessage(message);//사용자가 입력한 메세지 채팅창에 출력
    $("#question").val("");//질문 input 리셋
    }
    ```
  - 🏷️ 일일 박스오피스 또는 금주(차주) 개봉작 출력은 Thymeleaf(template engine)으로 처리
    ```html
           <!--  영화 정보 조회 기능-->
        <th:block th:if="${dailyBoxOfficeData}">
            <div class="part" >
                <p th:text="${dailyBoxOfficeData.boxOfficeResult.showRange}"></p>
            </div>
            <div>
                <div class="part" th:each="eachMovie : ${dailyBoxOfficeData.boxOfficeResult.dailyBoxOfficeList}">
                    <p>
                        <span th:text="${eachMovie.rnum}"></span>&nbsp;
                        <span th:text="${eachMovie.movieNm}"></span>&nbsp;
                        <span th:text="${eachMovie.openDt}"></span>
                    </p>
                </div>
            </div>
        </th:block>

    <!--        개봉 예정작 조회-->
        <th:block th:if="${comingSoonMovieList}">
            <div class="part" >
                <p>조회하신 주의 개봉작입니다.</p>
            </div>
            <div>
                <div class="part">
                    <p th:each="eachMovie : ${comingSoonMovieList}">
                        <span th:text="${eachMovie.value}"></span>&nbsp;
                        <span th:text="${eachMovie.key}"></span>&nbsp;
                    </p>
                </div>
            </div>
        </th:block>
    ```