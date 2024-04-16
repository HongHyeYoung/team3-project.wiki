# :pushpin:Login

### :heavy_check_mark:로그인
- 로그인 시 DB에 저장된 ID와 PW를 가져와 사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
- 로그인 성공 시 Session 생성 및 메인 페이지로 이동


### :computer:code
<details>
<summary>LoginController.java</summary>
    

    package popup.controller;

    import java.sql.SQLException;
    import java.util.ArrayList;
    import java.util.Calendar;
    import java.util.Date;
    import java.util.List;

    import javax.servlet.http.HttpSession;

    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.stereotype.Controller;
    import org.springframework.ui.Model;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RequestMethod;
    import org.springframework.web.bind.annotation.RequestParam;

    import popup.dto.Alarm;
    import popup.dto.Member;
    import popup.service.AlarmService;
    import popup.service.MemberService;
    import popup.vo.AlarmVo;

    @Controller
    public class LoginController {
	
	@Autowired
	MemberService memberService;
	
	@Autowired
	AlarmService alarmService;
	
	@RequestMapping(value = "/login", method = RequestMethod.GET)
	public String loginForm() {
		return "login";
	}
	
	@RequestMapping(value = "/login", method = RequestMethod.POST)
	public String login(@RequestParam("memberId") String memberId,
						@RequestParam("memberPw") String memberPw,
						HttpSession session,
						Model model) throws SQLException, Exception {
	
		String view = "error";
		
		Member member = memberService.getMemberByIdAndPw(memberId,memberPw);
		
		
		if(member.getMemberCompanyName().equals(null)) {
			session.setAttribute("memberName", member.getMemberNickname());
		}else {
			session.setAttribute("memberName", member.getMemberCompanyName());
		}
		
		if(member.getMemberType() != -1) {
			
		 session.setAttribute("memberId", member.getMemberId());
		 session.setAttribute("memberPw", member.getMemberPw());
		 session.setAttribute("memberNum", member.getMemberNum());

			int memberNum = (int) session.getAttribute("memberNum");	

			List<AlarmVo> getAlarm = alarmService.getAlarm(memberNum);

			// 현재 날짜와 시간 가져오기
			Date currentDate = new Date();

			// 차이가 0 이상인 알람과 differenceInDays 값을 저장할 리스트 생성
			List<AlarmVo> filteredAlarmList = new ArrayList<>();

			for (AlarmVo alarm : getAlarm) {
			    // Alarm 객체의 alarmTime에서 현재 날짜를 뺀 값 구하기
			    Date alarmTime = alarm.getAlarmTime();

			    // Date 객체를 Calendar 객체로 변환
			    Calendar calendarAlarmTime = Calendar.getInstance();
			    calendarAlarmTime.setTime(alarmTime);

			    Calendar calendarCurrentDate = Calendar.getInstance();
			    calendarCurrentDate.setTime(currentDate);

			    // 현재 날짜와 Alarm 날짜와의 차이 계산
			    long differenceInMilliseconds = calendarAlarmTime.getTimeInMillis() - calendarCurrentDate.getTimeInMillis();
			    long differenceInDays = differenceInMilliseconds / (24 * 60 * 60 * 1000);

			    alarm.setAlarmSub(differenceInDays+1);
			    // 차이가 0 이상인 경우에만 filteredAlarmList에 추가
			    if (differenceInDays >= 0) {
			        filteredAlarmList.add(alarm);

			    }
			}
			
			session.setAttribute("getAlarm", filteredAlarmList);
			
		 view = "redirect:/calendar";
		}
    
		if(member.getMemberType() == 0) {
			System.out.println(member.getMemberType());
			 session.setAttribute("memberId", member.getMemberId());
			 session.setAttribute("memberPw", member.getMemberPw());
			 session.setAttribute("memberNum", member.getMemberNum());
			 session.setAttribute("memberType", member.getMemberType());
			 
			
			 
			 view = "redirect:/adminviews";
		}
		
		if(member.getMemberType() == 1 || member.getMemberType() == 2) {
			System.out.println(member.getMemberType());
			 session.setAttribute("memberId", member.getMemberId());
			 session.setAttribute("memberPw", member.getMemberPw());
			 session.setAttribute("memberNum", member.getMemberNum());
			 session.setAttribute("memberType", member.getMemberType());
			 			 
			 view = "redirect:/card";
		}
	
		 return view;
	}
	
	@RequestMapping(value = "/logout", method = RequestMethod.GET)
	public String logout(HttpSession session) {
		
		if(session != null) {
			session.invalidate();
		}
		
		return "redirect:/login";
	    }	
    }

</details>

<details>
<summary>MemberService.java</summary>

    package popup.service;

    import java.sql.Date;
    import java.sql.SQLException;
    import java.util.HashMap;
    import java.util.List;

    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.stereotype.Service;

    import popup.dto.Member;
    import popup.mapper.MemberMapper;

    @Service
    public class MemberService {

	@Autowired
	MemberMapper memberMapper;
	
	public List<Member> getMember() throws SQLException, Exception{
		
		return memberMapper.getMember();
	}

	// 로그인
	public Member getMemberByIdAndPw(String memberId, String memberPw) throws Exception {

		Member member = memberMapper.getMemberByIdAndPw(memberId, memberPw);

		if (member == null) {
			throw new Exception("존재하지 않는 회원 입니다.");
		}

		return member;
	 }

    </details>
    
<details>
<summary>MemberMapper.xml</summary>


    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE mapper
    PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
    <mapper namespace="popup.mapper.MemberMapper">


	<resultMap id="memberResultMap" type="popup.dto.Member">
		<result property="memberNum" column="member_num" />
		<result property="memberId" column="member_id" />
		<result property="memberPw" column="member_pw" />
		<result property="memberNickname" column="member_nickname" />
		<result property="memberEmail" column="member_email" />
		<result property="memberType" column="member_type" />
		<result property="memberCompanyName"
			column="member_company_name" />
		<result property="memberCompanyNum" column="member_company_num" />
		<result property="memberPhoneNum" column="member_phone_num" />
		<result property="memberCreate" column="member_create" />
		<result property="memberUpdate" column="member_update" />

	</resultMap>




	<select id="getMemberByIdAndPw" resultMap="memberResultMap">
		SELECT
		member_num,
		member_id,
		member_pw,
		member_nickname,
		member_type,
		member_company_name,
		member_company_num,
		member_phone_num,
		member_create,
		member_update
		From Member
		WHERE member_id = #{memberId} AND member_pw = #{memberPw}

	</select>

    </details>

### :camera:view
<details>
<summary>Image</summary>
<img src="https://github.com/HongHyeYoung/team3-project/assets/103356641/cc7762e7-ff9f-4d0d-98d0-5b5cca8ab616">
</details>
