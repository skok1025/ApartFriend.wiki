# 유저리스트 API (/api/user/)
#### ■ author : 박경주
#### ■ request : post
#### ■ params : userVo (유저등록을 위한 vo)
                      - private String userId;
	              - private String unitNo;
	              - private String name;
	              - private String pwd;
	              - private String gender;
	              - private Integer phoneNum;
	              - private String regDate;
	              - private String cEmail;
	              - private String cAddr;
	              - private Integer roll;
	              - private Integer headHouse;
	              - private String useFlag;
	              - private String ssn;
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value="회원가입")
	//회원가입
	@PostMapping("/addUser")
	public ResponseEntity<JSONResult> addUser(@RequestBody UserVO userVO) throws Exception {
		
		try {
			
			result = userService.addUser(userVO);

		} catch (Exception e) {
			errMsg = "오류발생";
			return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail(errMsg));
		}
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원가입 성공", result));
		
	}
```
#### ■ Tase Case 코드
```java
//@Test
	public void addUser() throws Exception {
		UserVO userVO =new UserVO();

		userVO.setUserId("test14");
		userVO.setUnitNo("test12");
		userVO.setName("test12");
		userVO.setPwd("test12");
		userVO.setPhoneNum(123);
		userVO.setCEmail("test12");
		userVO.setCAddr("test12");
		userVO.setRoll(1);
		userVO.setHeadHouse(1);
		userVO.setUseFlag("12");
		userVO.setSsn("1232");

		ResultActions resultActions =
				mockMvc
				.perform(
						post("/addUser").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(userVO)));

		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		.andExpect(jsonPath("$.message", is("회원가입 성공")));
	}
``` 