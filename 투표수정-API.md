# 투표수정 API (/api/vote/)
#### ■ author : 김석현
#### ■ request : put
#### ■ params : voteVo (투표수정을 위한 vo)
                - no : 수정할 투표번호
                - title : 수정한 투표타이틀
                - start_timestamp : 수정한 투표시작시간
                - end_timestamp : 수정한 투표종료시간
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value = "투표수정 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "voteVo", value = "투표수정을 위한 vo", required = true, dataType = "VoteVo", defaultValue = "") 
	})
@PutMapping("/")
public ResponseEntity<JSONResult> editVote(@RequestBody @Valid VoteVO voteVo, BindingResult bindresult) {
		// 유효성 검사 실패시
		if (bindresult.hasErrors()) {
			List<FieldError> list = bindresult.getFieldErrors();
			String errMsg = "";
			for (FieldError err : list) {
				errMsg += err.getField() +"-"+err.getDefaultMessage()+"/";
			}
			errMsg += "오류발생";
			return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errMsg));
		}
		
		int result = voteService.updateVote(voteVo);
		
		return result == 1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("투표수정 성공", result))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("투표수정 실패"));
}
```
#### ■ Tase Case 코드
```java
/**
 * 투표 수정 테스트
 * @throws Exception 예외
*/
@Test
public void voteEdit() throws Exception {
		VoteVO vo = new VoteVO();
		vo.setNo(25);
		vo.setTitle("test title (change)");
		vo.setStart_timestamp("2020-06-21");
		vo.setEnd_timestamp("2020-06-25");
		
		VoteValueVO valueVo1 = new VoteValueVO();
		valueVo1.setOption("option name");
		valueVo1.setOption_count(0);
		
		List<VoteValueVO> voteValueList = new ArrayList<VoteValueVO>();
		voteValueList.add(valueVo1);
		vo.setVotevalueList(voteValueList);
		
		ResultActions resultActions = 
				mockMvc
				.perform(
						put("/api/vote/").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
				
		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")));
}
``` 