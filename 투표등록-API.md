# 투표조회 API (/api/vote/{startCol})
#### ■ author : 김석현
#### ■ request : post
#### ■ params : voteVo (투표등록을 위한 vo)
#### ■ response : 
#### ■ 실제동작코드
```java
@ApiOperation(value = "투표등록 API")
	@ApiImplicitParams({
		@ApiImplicitParam(name = "voteVo", value = "투표등록을 위한 vo", required = true, dataType = "VoteVo", defaultValue = "") 
	})
	@PostMapping("/")
	public ResponseEntity<JSONResult> addVote(@RequestBody @Valid VoteVO voteVo, BindingResult bindresult) {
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
		
		int result = voteService.addVote(voteVo);
		
		return result == 1 ? ResponseEntity.status(HttpStatus.CREATED).body(JSONResult.success("투표등록 성공", result))
				: ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("투표등록 실패"));
	}
```
#### ■ Tase Case 코드
```java
/**
	 * 투표 등록 테스트
	 * @throws Exception 예외
	 */
	@Test
	public void voteAdd() throws Exception {
		VoteVO vo = new VoteVO();
		vo.setTitle("test title");
		vo.setUser_id("skok1025");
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
						post("/api/vote/").contentType(MediaType.APPLICATION_JSON).content(new Gson().toJson(vo)));
				
		resultActions
		.andExpect(status().isCreated())
		.andExpect(jsonPath("$.result", is("success")));
	}

``` 