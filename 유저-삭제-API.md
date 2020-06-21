# 유저삭제 API (/api/user/)
#### ■ author : 박경주
#### ■ request : post
#### ■ params : userVo (유저삭제 위한 vo)
               
	              - private String pwd;
	             
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value="회원삭제")
	//회원삭제
	@PostMapping("/deleteUser")
	public ResponseEntity<JSONResult> deleteUser(@RequestBody UserVO userVO) throws Exception {
		try {
			result = userService.deleteUser(userVO);
		} catch (Exception e) {
			errMsg = "오류발생";
			return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail(errMsg));
		}
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원삭제 성공", result));
	}
```
#### ■ Tase Case 코드
```java
@Test
	public void deleteUser() throws Exception {

		UserVO userVO = new UserVO();

		userVO.setUserId("test14 update2");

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