# - 구성
  - ## 전체 파일 구성 및 DB
    |  서버단  |  View단  |
    | --- | --- |
    | <img height="400px" src="https://user-images.githubusercontent.com/116870719/234191888-978aae01-9e75-4576-988b-0d0bf7f6b7e7.png"/> | <img height="200px" src="https://user-images.githubusercontent.com/116870719/234191716-a7527981-1f6c-4ace-b2c0-9cec2721bd73.png"/> |

    | MemorandumDB |
    | --- |
    | <img height="700px" src="https://user-images.githubusercontent.com/116870719/234492448-a9f8baeb-c22d-495d-a5da-68c6ebb2f9b4.png" /> |
 > Approving_member 테이블은 전체 경찰관의 이름과 부서명을 데이터로 가지고 있습니다. <br>
 > Approved_member 테이블은 특정 결재문서의 ID 대해, 특정된 결재선의 ID를 가지고 있습니다.
  - **Serivce의 MemorandumService 클래스는 MemorandumCRUD 인터페이스를 Override**
    <br>
    :heavy_exclamation_mark: 이를 통해, 사용되고 있는 기능을 직관적으로 볼 수 있습니다.
    ```java
    public interface MemorandumCRUD{}
    public class MemorandumService implements MemorandumCRUD{}
    ```

# - 결재문서

<br>
<br>

## - 선행 조건
  - :label: **ApprovingMemberAllEntity** : 회원가입 시, ApprovingMemberAllEntity라는 결재선 테이블에 '이름', '부서명' 이 들어갑니다.
    ```java
    //경찰관 추가 form Post
    @PostMapping("/insert")
    public String policeAdd(PoliceDto policeDto) {
    //        경찰관 가입 시, ApprovingMemberAllEntity에 경찰이름, 부서명 넣기
        memorandumService.addApprovingMemberAllEntity(policeDto.getPoliceName(), policeDto.getDept().getDeptName());
        policeService.policeAdd(policeDto);
        return "redirect:/index";
    ```

  - :label: **HttpSession, Principal** : 결재문서 CRUD를 하기 위해서는 로그인한 정보를 HttpSession에 저장하는 작업이 선행되어야 합니다.  <br>
           결재문서 작성 시, Session에 저장된 PoliceId를 이용하여 PoliceEntity를 제작합니다.
    ```java
    //    현재 로그인한 경찰관에 대한, ID 값을 Session에 넣는다.
      @GetMapping("/index")
      public String index(HttpServletRequest request, HttpSession currentPoliceIdSession, Model model){
          Principal principal = request.getUserPrincipal();
          Long policeId= policeLoginService.findPoliceIdByEmail(principal.getName());
          currentPoliceIdSession.setAttribute("currentPoliceId", policeId.toString());
    ``` 

<br>
<br>

## - 작성(create)

  - :label: **List\<AprovingMemberAllDto\>** : 작성 페이지로 이동시에는 [전체 결재자 목록](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%84%A0%ED%96%89-%EC%A1%B0%EA%B1%B4-1)을 전달합니다. 
    ```java

    //    결재문서의 결재자 선택을 위해, 전체 경찰의 이름, 부서명 반환
        List<ApprovingMemberAllDto> approvingMemberNameDeptList = memorandumCRUD.showAllApprovingMemberNameDeptSelectedMemo();

    //        결재선 지정을 위해, ApprovingMemberAllDto 객체를 전달
        model.addAttribute("approveMember", new ApprovingMemberAllDto());
        model.addAttribute("approveMemberNameDept", approvingMemberNameDeptList);
        model.addAttribute("MemorandumDto", memorandumDto);
        return "memorandum/MemorandumWrite";
    ```
  - :label: **MemorandumCRUD, MemorandumFileService** : 작성을 실행하면, [결재선이 지정](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%83%9D%EC%84%B1create)되고, 결재문서, [결재문서 첨부파일](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%B2%A8%EB%B6%80create)이 작성(또는 생성) 됩니다.

<br>
<br>

## - 수정(update)

  - :label: 수정을 하기 위해서, 특정 결재문서를 들어가면 해당 결재문서의 내용, 첨부 파일, 결재선을 출력합니다.
  - :label: 수정을 실행하면, Thymeleaf에 받은 데이터를 주입하고 작성(또는 생성)을 재 실행합니다.

<br>
<br>

## - 조회(read) : 결재문서 송신함
  - :label: **[org.springframework.data.domain.pageable](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/domain/Pageable.html)** : 결재문서 조회는 springframework의 pageable 인터페이스로 페이지별 리스트를 출력합니다.
    > ❗ org.springframework.data.domain.pageable vs java.awt.print.pageable ❗

      ```java
      //    나의 결재문서 송신함(검색어가 있고 없고의 차이로 보여준다.)
      @GetMapping("/all")
      public String memorandumViewPage(Model model, @PageableDefault(page = 0, size = 15, sort = "memorandumId", direction = Sort.Direction.DESC) Pageable pageable, @RequestParam(value = "search", required = false) String search, HttpSession currentSession) {

        PoliceEntity policeEntity = memorandumCRUD.makePoliceEntityWithSessionPoliceId(memorandumCRUD.changeStringPoliceIdLongPoliceId(currentSession));
      //        검색어가 없는 경우
        Page<MemorandumDto> memorandumDtoPage = memorandumCRUD.findAllMemoNoSearch(policeEntity, pageable);
      //        검색어가 있는 경우
        if (search != null) {
            memorandumDtoPage = memorandumCRUD.findAllMemoWithSearch(search, pageable);
        }

      //        각 문서별 결재자 보이기
        List<MemoApprovedMemberDto> memoApprovedMemberDtoList = memorandumCRUD.showApprovingMemberListEachMemo(currentSession, pageable);

      //        Pagination 설정
        Long total = memorandumDtoPage.getTotalElements();
        int bockNum = 4;
        int nowPage = memorandumDtoPage.getNumber() + 1;
        int startPage = Math.max(1, memorandumDtoPage.getNumber() - bockNum);
        int endPage = memorandumDtoPage.getTotalPages();

        model.addAttribute("total", total);
        model.addAttribute("nowPage", nowPage);
        model.addAttribute("startPage", startPage);
        model.addAttribute("endPage", endPage);

        for(MemorandumDto each:memorandumDtoPage){
            System.out.println("This is memo's title :"+each.getMemorandumTitle());
          }
       ```

<br>
<br>

## - 조회(read) : 결재문서 수신함

  - :label: 현재 로그인한 경찰의 정보가 입력된 Police Entity가 결재선으로 지정된 결재문서의 '제목', '작성일'을 출력합니다. 

<br>
<br>

## - 삭제(delete)
  - :label: 결재문서를 삭제하면, 결재문서 내용, 첨부 파일도 삭제됩니다.

<br>
<br>

# - 결재선

<br>
<br>

## - 선행 조건
  - :label: 경찰관이 회원가입을 하게 되면, [Approving_member](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#%EC%A0%84%EC%B2%B4-%ED%8C%8C%EC%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B0%8F-db)테이블로 경찰관의 '이름', '부서명'이 들어갑니다.
  - ❗ 결재선은 [Approved_member](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#%EC%A0%84%EC%B2%B4-%ED%8C%8C%EC%9D%BC-%EA%B5%AC%EC%84%B1-%EB%B0%8F-db)테이블입니다.

<br>
<br>

## - 생성(create)
  - :label: 결재문서 작성 시, 결재선을 지정합니다.(1명 지정 가능)

<br>
<br>

## - 수정(update)
  - :label: 결재문서 수정 시, 지정된 결재선을 출력하고, 새로운 결재선을 지정할 수 있습니다.

<br>
<br>

## - 결재자의 (승인/반려) 처리
  - :label: 결재문서 작성 시, Approved_member 테이블의 approved 칼럼은 0(대기)로 지정됩니다.
  - :label: **Ajax** : 승인 또는 반려를 클릭 시, javascript로 클릭 이벤트가 발생한 곳의 index를 data로 전달하여, 승인 또는 반려 여부를 지정한 후, <br>
    Approved_member 테이블의 approved 항목을 업데이트 합니다.
    ```javascript
    // Memo 승인/반려 처리
    const approveMemo = document.querySelectorAll('.approveMemo');
    const memorandumId = document.querySelector('.currentMemoId');

    approveMemo.forEach((el, index)=>{
     el.addEventListener('click', (e)=>{
        e.preventDefault();
        
        if(e.currentTarget === e.target){
            console.log("This is "+index);

            $.ajax({
                url: "/memo/approve",
                method: "post",
                dataType: "JSON",
                data: {"approveNum" : index,
                        "currentMemoId" : memorandumId.value},
                success: function(successData){
                    if(successData == '0'){
                        confirm("승인 하시겠습니까?");
                    } else {
                        confirm("반려 하시겠습니까?");
                    }
                   }
               })
           }     
       });
    });    
    ```
   - :label: **RestController** : Ajax로 받은 값을 RestController의 메소드로 전달합니다. <br> approved 칼럼의 
업데이트가 완료 되면, RestController가 전달한 값으로 javascript 'confirm'함수를 실행합니다.
      ```java
          //    결재자가 결재 승인(반려) 실행
      @PostMapping("/approve")
      public ResponseEntity<String> approveMemo(@RequestParam("approveNum") String index, HttpSession currentSession, @RequestParam("currentMemoId") String memorandumId) {
        Long policeIdLong = memorandumService.changeStringPoliceIdLongPoliceId(currentSession);
        memorandumService.updateApprovedInMemoApprovingMember(index, policeIdLong, memorandumId);
        return new ResponseEntity<>(index, HttpStatus.OK);
      }
      ```

<br>
<br>

## - 삭제(delete)
  - :label: 결재문서를 삭제하면, 결재선도 삭제됩니다.

<br>
<br>

# - 첨부 파일

<br>
<br>

## - 선행 조건
  - :label: **application.yml** : application.yml 폴더에 파일 저장 위치, 파일 크기를 지정합니다.
  ```yaml
  spring:
   servlet:
    multipart:
      max-file-size: 500MB
      max-request-size: 500MB
      location: C:\Users\Public\PoliceOfficeUploadFiles\Files
  ```

<br>
<br>

## - 첨부(create)
  - ❗ 첨부파일을 넣을 시에는, 첨부파일이 들어갈 결재문서 조회가 선행됩니다. ❗  
  - :label: **MultipartFile, UUID** : 찾은 결재문서의 ID와, MultipartFile 타입의 첨부문서를 [저장 경로](https://github.com/ckdtls1124/Groupware_Project/wiki/Memorandum-CRUD#--%EC%84%A0%ED%96%89-%EC%A1%B0%EA%B1%B4-2)에 저장합니다. UUID를 이용하여, 동일한 파일일지라도, 서로 다른 이름을 만들어냅니다. 
    ```java
    @Value("${spring.servlet.multipart.location}")
    private String uploadPath;
    
     //   작성============================================
    public Long putFileIntoDB(MultipartFile multiFile, MemorandumDto memorandumDto, Long memorandumId, Long sessionPoliceIdLong) throws IOException {
    //        작성한 결재 문서 찾기
        Optional<MemorandumEntity> memorandumEntity = memorandumRepository.findById(memorandumId);

        if (memorandumEntity.isPresent() && !multiFile.isEmpty()) {
            String origName = multiFile.getOriginalFilename();
            String uuid = UUID.randomUUID().toString();
            String extension = origName.substring(origName.lastIndexOf("."));
            System.out.println("This is extension in file's original name :" + extension);
            String savedName = uuid + extension;
            String savedPath = uploadPath + savedName;

    //            경찰 Entity 넣기
    //                현재 Session 값을 Long 타입으로 변환하여, 해당 값을 가지고 있는 Police Entity를 넣는다.
            PoliceEntity policeEntity = new PoliceEntity();
            policeEntity.setPoliceId(sessionPoliceIdLong);

    //        위에서 찾은 memorandumEntity를 넣는다.
            MemorandumFileEntity memoFile = MemorandumFileEntity.builder().memorandumFileOriginalName(origName).memorandumFileSavedName(savedName).memorandumFilePath(savedPath).memorandumEntity(memorandumEntity.get()).police(policeEntity).build();
            multiFile.transferTo(new File(savedPath));
            MemorandumFileEntity savedFile = memorandumFileRepository.save(memoFile);
            return savedFile.getMemorandumFileId();
        }
        return null;
    }
    //   작성============================================
    ```

<br>
<br>

## - 첨부파일 다운로드
  - ❗ [RFC-3986 Uniform Resource Identifier](https://datatracker.ietf.org/doc/html/rfc3986#section-1.1)
  - :label: 결재문서 상세 조회 후, 파일명을 클릭하면 실행됩니다.
  - :label: **UrlResource, UriUtils, HttpHeaders** :  [Content_Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition)에 따라, ``` "attachment; filename=\""+encodedFileName+"\"" ``` 를 HttpHeaders에 설정하여 다운로드를 가능케 하고, Body에 UrlResource 객체를 주입합니다. 
    ```java
    //    첨부 파일 다운로드
    @GetMapping("/attach/{id}")
    public ResponseEntity<Resource> downloadAttach(@PathVariable Long id) throws MalformedURLException{

        MemorandumFileEntity file = memorandumFileRepository.findById(id).orElse(null);
        UrlResource resource = new UrlResource("file:"+file.getMemorandumFilePath());
        String encodedFileName = UriUtils.encode(file.getMemorandumFileOriginalName(), StandardCharsets.UTF_8);
        String contentDisposition = "attachment; filename=\""+encodedFileName+"\"";

        return ResponseEntity.ok().header(HttpHeaders.CONTENT_DISPOSITION, contentDisposition).body(resource);
    }
    ```

<br>
<br>

## - 조회(read)
  - :label: 결재문서 조회를 먼저 실행한 후, 해당 결재문서 ID의 첨부파일을 조회합니다.


<br>
<br>

## - 수정(update) 및 삭제(delete)

  - 🏷️ 한 결재문서를 상세 조회 후, 첨부된 파일명 뒤에 '삭제'버튼을 클릭하여 삭제합니다.


<br>
<br>

# View

## - 페이지 구분 

  - 🏷️ MemorandumWrite.html 과 MemorandumUpdate.html을 구분한 이유 : 결재문서 수정 시에는, 수정하고자 하는 결재문서의 데이터를 View에 전달해야 하기 때문입니다.




