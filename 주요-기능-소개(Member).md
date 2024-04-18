## :pushpin: Member

### :heavy_check_mark: 회원 가입


### :computer: code 

<details>
<summary>RegisterController.java</summary>
    

    package popup.controller;

    import java.sql.SQLException;

    import javax.servlet.http.HttpSession;

    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.stereotype.Controller;
    import org.springframework.ui.Model;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RequestMethod;
    import org.springframework.web.bind.annotation.RequestParam;

    import popup.dto.Member;
    import popup.service.MemberService;

    @Controller
    public class RegisterController {
	
	@Autowired
	MemberService memberService;
	

	
	@RequestMapping(value = "/register", method = RequestMethod.GET)
	public String registerForm() {
		return "register";
	}
	
	
	
	//일반 회원가입
	@RequestMapping(value = "/general", method = RequestMethod.GET)
	public String generalForm() {
		return "general";
	}
	
	@RequestMapping(value = "/general", method = RequestMethod.POST)
	public String general(@RequestParam("memberId") String memberId,
						  @RequestParam("memberPw") String memberPw,
						  @RequestParam("memberNickname") String memberNickname,
						  @RequestParam("memberEmail") String memberEmail,
						  @RequestParam("memberPhoneNum") long memberPhoneNum,
						  Model model) throws  Exception{
		String view = "/error";
		int memberType = 1;
		
	
	        boolean member = memberService.insertGeneralMember(memberId,memberPw,memberNickname,memberEmail,memberPhoneNum,memberType);
			
		if(member == true) {
				 view = "/login";
			}	
		
		

		return view;
	}
	
	
	
	
	
	
	
	//비지니스 회원가입
	@RequestMapping(value = "/business", method = RequestMethod.GET)
	public String businessForm() {
		return "business";
	}
	
	
	
	@RequestMapping(value = "/business", method = RequestMethod.POST)
	public String business(@RequestParam("memberId") String memberId,
						  @RequestParam("memberPw") String memberPw,
						  @RequestParam("memberEmail") String memberEmail,
						  @RequestParam("memberCompanyName") String memberCompanyName,
						  @RequestParam("memberCompanyNum") long memberCompanyNum,
						  @RequestParam("memberPhoneNum") long memberPhoneNum,
						  Model model) throws Exception{
		String view = "/error";
		int memberType = -1;
		
	
		
			
			boolean member = memberService.insertBusinessMember(memberId,memberPw,memberEmail, 
                        memberCompanyName,memberCompanyNum,memberPhoneNum,memberType);
			
			if(member == true) {
			 view = "/login";
			}
		
	
		return view;
          }
	
     }

</details>

### :camera: view

<details>
<summary>Image</summary>
<img src="https://github.com/HongHyeYoung/team3-project/assets/103356641/752b0db9-6e66-4fd4-9a2f-f1a4ddaa6271">

<img src="https://github.com/HongHyeYoung/team3-project/assets/103356641/95df95f7-37c3-4f03-9b6e-0b1b51534f77">
</details>


---

### :heavy_check_mark: MyPage(회원 정보 수정)


### :computer: code 

<details>
<summary>MyPageController.java</summary>
    

    package popup.controller;

     import java.sql.SQLException;
     import java.util.Arrays;
     import java.util.HashMap;
     import java.util.List;
     import java.util.Map;
     import java.util.Map.Entry;

     import javax.servlet.http.HttpSession;

     import java.sql.Date;
     import java.time.LocalDate;
     import java.time.LocalDateTime;
     import java.time.format.DateTimeFormatter;

    import org.apache.ibatis.annotations.Param;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.stereotype.Controller;
    import org.springframework.ui.Model;
    import org.springframework.web.bind.annotation.ModelAttribute;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RequestMethod;
    import org.springframework.web.bind.annotation.RequestParam;
    import org.springframework.web.bind.annotation.RequestPart;
    import org.springframework.web.multipart.MultipartFile;
    import org.springframework.web.servlet.mvc.support.RedirectAttributes;

    import popup.dto.Member;
    import popup.dto.Store;
    import popup.service.AlarmService;
    import popup.service.FavoriteService; 
    import popup.service.MemberService;
    import popup.service.OpenStoreService;
    import popup.service.ReplyService;
    import popup.service.StoreService;
    import popup.vo.ReplyVo;
    import popup.vo.StoreVo;

    @Controller
    public class MyPageController {

	@Autowired
	MemberService memberService;

	@Autowired
	FavoriteService favoriteService;
	
	@Autowired
	AlarmService alarmService;
	
	@Autowired
	OpenStoreService openStoreService;
	
	@Autowired
	ReplyService replyService;

	@RequestMapping(value = "/mypage", method = RequestMethod.GET)
	public String viewMyPage(Model model, HttpSession session) throws Exception {
		// 현재 로그인한 사용자의 정보를 가져옵니다.
		String memberId = (String) session.getAttribute("memberId");
		Member member = memberService.getMemberById2(memberId);

		System.out.println(member);
		// 모델에 사용자 정보를 추가합니다.
		model.addAttribute("member", member);

		return "mypage";
	}

	@RequestMapping(value = "/mypageUpdate", method = RequestMethod.GET)
	public String viewMyPageUpdate(Model model, HttpSession session) throws Exception {
		// 현재 로그인한 사용자의 정보를 가져옵니다.
		String memberId = (String) session.getAttribute("memberId");
		Member member = memberService.getMemberById2(memberId);

		System.out.println(member);
		// 모델에 사용자 정보를 추가합니다.
		model.addAttribute("member", member);

		return "mypageUpdate";
	}

	// 회원정보 수정
	@RequestMapping(value = "/mypageUpdate", method = RequestMethod.POST)
	public String updateMember(@RequestParam("memberId") String memberId, @RequestParam("memberPw") String memberPw,
			@RequestParam("memberPwCheck") String memberPwCheck,
			@RequestParam(value = "memberNickname", required = false) String memberNickname,
			@RequestParam("memberEmail") String memberEmail, @RequestParam("memberType") int memberType,
			@RequestParam("memberCompanyNum") int memberCompanyNum, // 사업자 번호
			Model model, RedirectAttributes redirectAttributes) {
		System.out.println("Here In Controller");

		if (!memberPw.equals(memberPwCheck)) {
			// 비밀번호와 비밀번호 확인이 일치하지 않을 경우
			return "redirect:/mypageUpdate";
		}
		try {
			// 회원 정보를 HashMap으로 구성
			HashMap<String, Object> memberInfo = new HashMap<>();
			memberInfo.put("memberId", memberId);
			memberInfo.put("memberPw", memberPwCheck);
			memberInfo.put("memberNickname", memberNickname);
			memberInfo.put("memberEmail", memberEmail);
			memberInfo.put("memberType", memberType);

			// 비즈니스 회원인 경우에만 사업자 번호 업데이트
			if (memberType == 2) {
				memberInfo.put("memberCompanyNum", memberCompanyNum);
			}

			// 생성일을 회원가입 날짜로 설정
			LocalDate signUpDate = LocalDate.now();
			Date memberCreate = Date.valueOf(signUpDate);
			memberInfo.put("memberCreate", memberCreate);

			// 수정일을 현재 날짜로 설정
			LocalDateTime now = LocalDateTime.now();
			DateTimeFormatter dateTimeFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");
			String formattedModifiedDate = now.format(dateTimeFormatter);
			Date memberUpdate = Date.valueOf(LocalDate.parse(formattedModifiedDate.substring(0, 10)));
			memberInfo.put("memberUpdate", memberUpdate);

			// 회원 정보 업데이트
			updateMember(memberInfo);

			// 수정된 회원 정보를 다시 조회하여 모델에 추가
			Member updatedMember;
			try {
				updatedMember = memberService.getMemberById2(memberId);
			} catch (Exception e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
				return "/mypageUpdate";
			}
			model.addAttribute("member", updatedMember);

			redirectAttributes.addFlashAttribute("success", "회원 정보가 수정되었습니다.");
			return "redirect:/mypage";
		} catch (IllegalArgumentException e) {
			redirectAttributes.addFlashAttribute("error", e.getMessage());
			return "redirect:/error";
		}
	}

	// 회원 정보 업데이트
	private void updateMember(HashMap<String, Object> memberInfo) {
		// memberId 가져오기
		String memberId = (String) memberInfo.get("memberId");

		// memberPw 가져오기
		String memberPw = (String) memberInfo.get("memberPw");

		// nickname 가져오기
		String memberNickname = (String) memberInfo.get("memberNickname");

		// email 가져오기
		String memberEmail = (String) memberInfo.get("memberEmail");

		// memberType 가져오기
		int memberType = (int) memberInfo.get("memberType");

		// createdDate 가져오기
		// 필요에 따라 적절한 처리를 수행하여 생성일 정보를 설정

		// modifiedDate 가져오기
		// 필요에 따라 적절한 처리를 수행하여 수정일 정보를 설정

		// Member 객체 생성
		Member modifiedMember = new Member();
		modifiedMember.setMemberId(memberId);
		modifiedMember.setMemberPw(memberPw);
		modifiedMember.setMemberNickname(memberNickname);
		modifiedMember.setMemberEmail(memberEmail);
		modifiedMember.setMemberType(memberType);

		// 비즈니스 회원인 경우에만 사업자 번호 업데이트
		if (memberType == 2) {
			int memberCompanyNum = (int) memberInfo.get("memberCompanyNum");
			modifiedMember.setMemberCompanyNum(memberCompanyNum);
		}

		// 업데이트 로직 구현
		memberService.updateMember(modifiedMember);
	}


</details>

### :camera: view
<details>
<summary>Image</summary>
<img src="https://github.com/HongHyeYoung/team3-project/assets/103356641/e0dd99a2-729e-4eeb-afea-b87e5825b8b9">

</details>


