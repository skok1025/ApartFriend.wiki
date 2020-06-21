# 유저리스트 API (/api/user/)
#### ■ author : 박경주
#### ■ request : post
#### ■ params : userVo (유저리스트 위한 vo)
               
	              - private String useFlag;
	             
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value="회원정보 수정")
	//회원정보 수정
	@PostMapping("/updateUser")
	public ResponseEntity<JSONResult> updateUser(@RequestBody UserVO userVO) throws Exception {
		System.out.println("userVO check1 ::: " + userVO);
		try {
			result = userService.updateUser(userVO);
			System.out.println("result check ::: " + result);
			System.out.println("userVO check2 ::: " + userVO);
		} catch (Exception e) {
			errMsg = "오류발생";
			return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail(errMsg));
		}
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원수정 성공", result));
	}
```
#### ■ Tase Case 코드
```java
//@Test
	public void updateUser() throws Exception {

		UserVO userVO = new UserVO();

		userVO.setUserId("test14 update2");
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
						post("/updateUser").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(userVO)));

		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		.andExpect(jsonPath("$.message", is("회원수정 성공")));

	}
``` 