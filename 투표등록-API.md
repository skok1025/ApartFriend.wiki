# 투표조회 API (/api/vote/{startCol})
#### ■ author : 김석현
#### ■ request : get
#### ■ params : Long startCol - 시작인덱스
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value = "투표조회 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "startCol", value = "시작 인덱스", required = true, dataType = "Long", defaultValue = "") })
	@GetMapping("/{startCol}")
	public ResponseEntity<JSONResult> voteList(@PathVariable(value="startCol") Long startCol) {
		List<VoteVO> list = voteService.getVoteList(startCol);
		return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("투표조회 성공", list));
	}
```
#### ■ Tase Case 코드
```java
/**
	 * 투표 리스트 조회 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void voteList() throws Exception {
		ResultActions resultActions =
				mockMvc
				.perform(
						get("/api/vote/0").contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		.andExpect(jsonPath("$.message", is("투표조회 성공")));
						
	}
``` 