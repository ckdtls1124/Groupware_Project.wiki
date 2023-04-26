## - 구성
  - 전체 파일
    |  서버단  |  View단  |
    | --- | --- |
    | <img height="400px" src="https://user-images.githubusercontent.com/116870719/234191888-978aae01-9e75-4576-988b-0d0bf7f6b7e7.png"/> | <img height="200px" src="https://user-images.githubusercontent.com/116870719/234191716-a7527981-1f6c-4ace-b2c0-9cec2721bd73.png"/> |

  - **Serivce의 MemorandumService 클래스는 MemorandumCRUD 인터페이스를 Override**
    <br>
    :heavy_exclamation_mark: 이를 통해, 사용되고 있는 기능을 직관적으로 볼 수 있다.
    ```java
    public interface MemorandumCRUD{}
    public class MemorandumService implements MemorandumCRUD{}
    ```

## - 결재문서

### - 선행 조건
  - :label: **ApprovingMemberAllEntity** : 회원가입 시, ApprovingMemberAllEntity라는 결재선 테이블에 '이름', '부서명' 이 들어갑니다.
    ```java
    @Controller
    @RequestMapping("/police")
    @RequiredArgsConstructor
    public class PoliceController {

        //경찰관 추가 form Post
    @PostMapping("/insert")
    public String policeAdd(PoliceDto policeDto) {
    //        경찰관 가입 시, ApprovingMemberAllEntity에 경찰이름, 부서명 넣기
        memorandumService.addApprovingMemberAllEntity(policeDto.getPoliceName(), policeDto.getDept().getDeptName());
        policeService.policeAdd(policeDto);
        return "redirect:/index";
    }
    }
    ```

  - :label: **HttpSession, Principal** : 결재문서 CRUD를 하기 위해서는 로그인한 정보를 HttpSession에 저장하는 작업이 선행되어야 합니다.
    ```java
    //    현재 로그인한 경찰관에 대한, ID 값을 Session에 넣는다.
      @GetMapping("/index")
      public String index(HttpServletRequest request, HttpSession currentPoliceIdSession, Model model){
          Principal principal = request.getUserPrincipal();
          Long policeId= policeLoginService.findPoliceIdByEmail(principal.getName());
          currentPoliceIdSession.setAttribute("currentPoliceId", policeId.toString());
    ```
  - :label: **PoliceEntity** : 결재문서 작성 시, Session에 저장된 PoliceId를 이용하여 PoliceEntity를 제작합니다.
    ```java
        //    session의 PoliceId를 Long 타입으로 변환
    public Long changeStringPoliceIdLongPoliceId(HttpSession currentSession) {
        Long policeId = Long.valueOf(String.valueOf(currentSession.getAttribute("currentPoliceId")));
        return policeId;
    }

    //    경찰 Entity 제작
    public PoliceEntity makePoliceEntityWithSessionPoliceId(Long policeId) {
        PoliceEntity policeEntity = new PoliceEntity();
        policeEntity.setPoliceId(policeId);
        return policeEntity;
    }
    ```


### - 작성(create)

  - :label: **List\<AprovingMemberAllDto\>** : 작성 페이지로 이동시에는 전체 결재자 목록을 전달합니다. 
  - :label: **MemorandumCRUD, MemorandumFileService** : 작성을 실행하면, 결재선이 지정되고, 결재문서, 결재문서 첨부파일이 들어갑니다.
    ```java
    @Controller
    @RequestMapping("/memo")
    @RequiredArgsConstructor
    public class MemorandumController {
    //  작성 ==========================================================================
    
    //    결재 문서 작성 페이지 이동
    @GetMapping({"/memoWritePage"})
    public String memorandumWritePage(MemorandumDto memorandumDto, Model model) {
    //    결재문서의 결재자 선택을 위해, 전체 경찰의 이름, 부서명 반환
        List<ApprovingMemberAllDto> approvingMemberNameDeptList = memorandumCRUD.showAllApprovingMemberNameDeptSelectedMemo();

    //        결재선 지정을 위해, ApprovingMemberAllDto 객체를 전달
        model.addAttribute("approveMember", new ApprovingMemberAllDto());
        model.addAttribute("approveMemberNameDept", approvingMemberNameDeptList);
        model.addAttribute("MemorandumDto", memorandumDto);
        return "memorandum/MemorandumWrite";
         }

    //    결재 문서 작성
    @PostMapping("/write")
    public String memorandumWrite(MemorandumDto memorandumDto, @RequestParam("file") List<MultipartFile> files, HttpSession currentSession, @RequestParam("policeName") String policeName) throws IOException {
    
    //            현재 Police ID를 Session에서 받아온다.
        Long policeIdLong = memorandumCRUD.changeStringPoliceIdLongPoliceId(currentSession);

    //        결재 문서 작성
        Long memorandumId = memorandumCRUD.writeMemorandum(memorandumDto, policeIdLong);
    //      결재 문서의 결재선 지정
        memorandumCRUD.setApprovingMember(policeName, memorandumId);

    //        파일 첨부 -> 작성한 결재 문서를 다시 찾아서, 해당 문서를 파일 테이블에 주입
        for (MultipartFile multipartFile : files) {
            memorandumFileService.putFileIntoDB(multipartFile, memorandumDto, memorandumId, policeIdLong);
             }

            return "redirect:/memo/all";
        }
    }
    //  작성 ==========================================================================
    ```

### - 수정(update)

### - 조회(read)

### - 삭제(delete)

## - 결재선

### - 선행 조건

### - 생성(create)

### - 지정(update)

### - 삭제(delete)

## - 첨부 파일

### - 선행 조건

### - 첨부(create)

### - 조회(read)

### - 수정(update)

### - 삭제(delete)

## View





