# 투표조회 API (/api/vote/)
#### ■ author : 김석현
#### ■ request : delete
#### ■ params : voteVo (투표삭제을 위한 vo)
                - no : 삭제할 투표번호
                - del_timestamp : 삭제시간 (존재유무로 삭제판단)
                - user_id : 삭제할 user_id (등록한 id 와 다르면 삭제 진행 x )
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value = "투표삭제 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "voteVo", value = "투표삭제을 위한 vo", required = true, dataType = "VoteVo", defaultValue = "") 
	})
	@DeleteMapping("/")
	public ResponseEntity<JSONResult> deleteVote(@RequestBody VoteVO voteVo, BindingResult bindresult) {
		
		int result = voteService.deleteVote(voteVo);
		
		return result == 1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("투표삭제 성공", result))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("투표삭제 실패"));
	}
```
#### ■ Tase Case 코드
```java
/**
	 * 투표 삭제 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void voteDelete() throws Exception {
		VoteVO vo = new VoteVO();
		vo.setNo(26);
		vo.setDel_timestamp("2020-06-21");
		vo.setUser_id("skok1025");
		
		ResultActions resultActions = 
				mockMvc
				.perform(
						delete("/api/vote/").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
				
		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")));
	}
``` 