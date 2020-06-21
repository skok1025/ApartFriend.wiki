# 유저리스트 API (/api/user/)
#### ■ author : 박경주
#### ■ request : post
#### ■ params : userVo (유저리스트 위한 vo)
               
	              - private String useFlag;
	             
#### ■ response : 
#### ■ 실제동작코드
```java
//모든 유저정보 get
	@ApiOperation(value="모든 유저정보 리스트")
	@GetMapping("/userList")
	public ResponseEntity<JSONResult> userList() throws Exception {

		List<UserVO> userList = null;
		 errMsg = "";

		try {
			userList = userService.getUserList();
		} catch (Exception e) {
			errMsg = "오류발생";
			return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail(errMsg));
		}
		
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("유저리스트정보조회 성공", userList));
	}
```
#### ■ Tase Case 코드
```java
//@Test
	public void voteList() throws Exception {
		ResultActions resultActions =
				mockMvc
				.perform(
						get("/userList").contentType(MediaType.APPLICATION_JSON));

		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		.andExpect(jsonPath("$.message", is("유저리스트정보조회 성공")));

	}
``` 