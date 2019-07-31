# 관리자 API

### 0. 관리자 id 중복 체크

- REQUEST

  - url : /api/admin/idcheck/{id}

  - method: GET

  - parameter

    | parameter | 이름   | 제한   | 필수여부 | 타입   |
    | --------- | ------ | ------ | -------- | ------ |
    | id        | 아이디 | 4~12자 | Y        | String |

  

- RESPONSE

  - 200

  ```json
  {
    "result" : "success",
    "data" : false, // is_exist : false 
    "message" : null
  }
  ```

  

  - 400

  ```JSON
  {
    "result" : "fail",
    "data" : true,// is_exist : true 
    "message" : "존재하는 아이디 입니다. 다른 id를 입력해주세요."
  }
  ```



- 실제 동작 코드

```JAVA
@ApiOperation(value="관리자 id 중복확인")
@GetMapping("/idcheck/{id}")
public ResponseEntity<JSONResult> idCheck(
    @PathVariable("id") String id
){	
	if( id != null ) {
		Boolean is_exist = adminService.idCheck(id);
		if(is_exist) {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST)
					.body(JSONResult.fail("존재하는 아이디 입니다. 다른 id를 입력해주세요.",is_exist ));
		} 
			return ResponseEntity.status(HttpStatus.OK)
				.body(JSONResult.success(is_exist));	
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST)
					.body(JSONResult.fail("아이디를 입력해 주세요."));	
		}

	}
```



- 테스트 코드

```JAVA
// A.관리자 추가
// A-0.중복확인
@Test 
public void idCheckTest() throws Exception {

//존재하는 id
mockMvc.perform(get("/api/admin/idcheck/{id}", "test"))
.andDo(print())
.andExpect(jsonPath("$.result", is("fail")))
.andExpect(jsonPath("$.data", is(true)));

//존재하지 않는 id
mockMvc.perform(get("/api/admin/idcheck/{id}", "test1"))
.andDo(print())
.andExpect(jsonPath("$.result", is("success")))
.andExpect(jsonPath("$.data", is(false)));

}
```



### 1. 관리자 추가 

- REQUEST

  - url : /api/admin/join
  - method : PUT
  - parameter

  | parameter | 이름     | 제한   | 필수여부 | 타입   |
  | --------- | -------- | ------ | -------- | ------ |
  | id        | 아이디   | 4~12자 | Y        | String |
  | password  | 비밀번호 | 4~16자 | Y        | String |

- RESPONSE

  - 200

  ```json
   {
    "result" : "success",
    "data" : 1, // insert된 관리자의 no값
     "message" : null
  }
  ```

  - 400

  ```json
  {
    "result" : "fail",
    "data" : {
      "password" : "비밀번호를 입력해주세요.(4~16자)",
      "id" : "id를 입력해주세요.(4~12자)"
    },
    "message" : "필수항목을 입력해주세요"
  }
  ```

  

- 실제 동작 코드

```java
@ApiOperation(value="관리자 가입")
@PutMapping("/join")
public ResponseEntity<JSONResult> join(
@RequestBody @Valid AdminVo adminVo,
BindingResult valid
) throws IOException {
    if(valid.hasErrors()) {
        Map<String, String> errMap = new HashMap<String, String>();
        for(ObjectError err : valid.getAllErrors()) {
            FieldError f = (FieldError) err;
            errMap.put(f.getField(), f.getDefaultMessage());
        }
        return  ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body(JSONResult.fail("필수항목을 입력해주세요", errMap));
    }

    Long admin_no = adminService.join(adminVo);

    return ResponseEntity.status(HttpStatus.OK)
    .body(JSONResult.success(admin_no));
}
```



- 테스트 코드

```java
// A-1.관리자 추가 성공
@Test 
@Rollback(true)
public void insertTest() throws Exception {
    AdminVo adminVo = new AdminVo();
    adminVo.setId("test");
    adminVo.setPassword("test");

    mockMvc.perform(put("/api/admin/join").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(adminVo)))
        .andDo(print())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data", notNullValue()));

}

// A-2.관리자 추가 실패 (입력조건미충족)
@Test 
public void insertFailTest() throws Exception {
    AdminVo adminVo = new AdminVo();
    adminVo.setId("tes");
    adminVo.setPassword("tet");

    mockMvc.perform(put("/api/admin/join").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(adminVo)))
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")));

}


```



### 2. 관리자 로그인

- REQUEST
  - url : /api/admin/login
  - method: POST
  - parameter

| parameter | 이름     | 제한   | 필수여부 | 타입   |
| --------- | -------- | ------ | -------- | ------ |
| id        | 아이디   | 4~12자 | Y        | String |
| password  | 비밀번호 | 4~16자 | Y        | String |



- RESPONSE

  - 200

  ```
  {
    "result" : "success",
    "data" : {
      "no" : 1,
      "id" : "test",
      "password" : null,
      "update_password" : null,
      "role" : "ADMIN"
    },
    "message" : null
  }
  
  ```

  - 400

  ```
   {
    "result" : "fail",
    "data" : null,
    "message" : "id및 password를 확인해 주세요."
  }	
  
  ```

  

- 실제 동작 코드

```JAVA
    @ApiOperation(value="관리자 로그인")
    @PostMapping("/login")
    public ResponseEntity<JSONResult> login(
        @RequestBody @Valid AdminVo adminVo,
        BindingResult valid
    ) throws IOException {

            if(valid.hasErrors()) {
                Map<String, String> errMap = new HashMap<String, String>();
                for(ObjectError err : valid.getAllErrors()) {
                    FieldError f = (FieldError) err;
                    errMap.put(f.getField(), f.getDefaultMessage());
                }

                return  ResponseEntity.status(HttpStatus.BAD_REQUEST)
                        .body(JSONResult.fail("필수항목을 입력해주세요", errMap));
            }

            AdminVo getAdminVo = adminService.getByIdPwd(adminVo);

            if(getAdminVo == null) {
                return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                        .body(JSONResult.fail("id및 password를 확인해 주세요."));
            }

            return ResponseEntity.status(HttpStatus.OK)
                    .body(JSONResult.success(getAdminVo));
        }

```



- 테스트 코드

```JAVA
// C.관리자 로그인 
@Ignore
@Test 
public void adminLogin() throws Exception {
    AdminVo adminVo = new AdminVo();
    adminVo.setId("test");
    adminVo.setPassword("test");

    mockMvc.perform(post("/api/admin/login").contentType(MediaType.APPLICATION_JSON)
        .content(new Gson().toJson(adminVo)))
        .andDo(print())
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data.id", is("test")));


    adminVo.setId("test123");
    mockMvc.perform(post("/api/admin/login").contentType(MediaType.APPLICATION_JSON)
        .content(new Gson().toJson(adminVo)))
        .andDo(print())
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.result", is("fail")))
        .andExpect(jsonPath("$.message", is("id및 password를 확인해 주세요.")));

}


```





### 3. 관리자 비밀번호 수정

- REQUEST

  - url : /api/admin/modify
  - method: POST
  - parameter

  | parameter       | 이름          | 제한   | 필수여부 | 타입   |
  | --------------- | ------------- | ------ | -------- | ------ |
  | id              | 아이디        | 4~12자 | Y        | String |
  | password        | 비밀번호      | 4~16자 | Y        | String |
  | update_password | 수정 비밀번호 | 4~16자 | Y        | String |

- RESPONSE

  - 200

  ```
  {
    "result" : "success",
    "data" : 1, // 수정된 row count	
    "message" : null
  }
  
  ```

  - 400

  ```json
  {
    "result" : "fail",
    "data" : 0, // 수정된 row count
    "message" : "비밀번호 변경 실패"
  }
  
  ```

  

- 실제 동작 코드

```java
@ApiOperation(value="관리자 비밀번호 변경")
@PostMapping("/modify")
public ResponseEntity<JSONResult> modify(
    @RequestBody @Valid AdminVo adminVo,
    BindingResult valid
) throws IOException {

    if(valid.hasErrors()) {
        Map<String, String> errMap = new HashMap<String, String>();
        for(ObjectError err : valid.getAllErrors()) {
            FieldError f = (FieldError) err;
            errMap.put(f.getField(), f.getDefaultMessage());
        }
        return  ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body(JSONResult.fail("필수항목을 입력해주세요", errMap));
    }


    int count = adminService.updateAdmin(adminVo);
    if(count == 1) {
        return ResponseEntity.status(HttpStatus.OK)
        .body(JSONResult.success(count));
    } else {
        return  ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body(JSONResult.fail("비밀번호 변경 실패",count));
    }

}

```



- 테스트 코드

```json
	// B-1. 비밀번호 수정 성공
	@Test 
	@Rollback(true)
	public void updateTest() throws Exception {
		AdminVo adminVo = new AdminVo();
		adminVo.setId("test");
		adminVo.setPassword("test");
		adminVo.setUpdate_password("test_update");
		
		mockMvc.perform(post("/api/admin/modify").contentType(MediaType.APPLICATION_JSON)
				.content(new Gson().toJson(adminVo)))
				.andDo(print())
				.andExpect(jsonPath("$.result", is("success")))
				.andExpect(jsonPath("$.data", is(1)));
		
	}
	
	// B-2. 비밀번호 수정 실패 (비밀번호 틀림)
	@Test 
	public void updateFailTest() throws Exception {
		AdminVo adminVo = new AdminVo();
		adminVo.setId("test");
		adminVo.setPassword("test_fail");
		adminVo.setUpdate_password("test_update");
		
		mockMvc.perform(post("/api/admin/modify").contentType(MediaType.APPLICATION_JSON)
				.content(new Gson().toJson(adminVo)))
				.andDo(print())
				.andExpect(jsonPath("$.result", is("fail")))
				.andExpect(jsonPath("$.message", is("비밀번호 변경 실패")));
		
	}

```



### 4. 관리자 삭제

- REQUEST

  - url : /api/admin/delete
  - method: 
  - parameter

  | parameter | 이름     | 제한   | 필수여부 | 타입   |
  | --------- | -------- | ------ | -------- | ------ |
  | id        | 아이디   | 4~12자 | Y        | String |
  | password  | 비밀번호 | 4~16자 | Y        | String |

- RESPONSE

  - 200

  ```
  {
    "result" : "success",
    "data" : 1, // 삭제된 row count
    "message" : null
  }
  
  ```

  - 400

  ```
  {
    "result" : "fail",
    "data" : 0,
    "message" : "삭제 실패"
  }
  
  ```

  

- 실제 동작 코드

```java
@ApiOperation(value="관리자 삭제")
@PostMapping("/delete")
public ResponseEntity<JSONResult> delete(
    @RequestBody @Valid AdminVo adminVo,
    BindingResult valid
) throws IOException {


    if(valid.hasErrors()) {
        Map<String, String> errMap = new HashMap<String, String>();
        for(ObjectError err : valid.getAllErrors()) {
            FieldError f = (FieldError) err;
            errMap.put(f.getField(), f.getDefaultMessage());
        }
        return  ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body(JSONResult.fail("필수항목을 입력해주세요", errMap));
    }

    int count = adminService.deleteAdmin(adminVo);
    if(count == 1) {
        return ResponseEntity.status(HttpStatus.OK)
        .body(JSONResult.success(count));
    } else {
        return  ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body(JSONResult.fail("삭제 실패", count));
    }

}

```



- 테스트 코드

```java
// D.관리자 삭제
@Test
@Rollback(true)
public void adminDelete() throws Exception {
    AdminVo adminVo = new AdminVo();
    adminVo.setId("test");
    adminVo.setPassword("test");

    mockMvc.perform(post("/api/admin/delete").contentType(MediaType.APPLICATION_JSON)
        .content(new Gson().toJson(adminVo)))
        .andDo(print())
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data", is(1)));

    adminVo.setId("test_fail");
    mockMvc.perform(post("/api/admin/delete").contentType(MediaType.APPLICATION_JSON)
        .content(new Gson().toJson(adminVo)))
        .andDo(print())
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.result", is("fail")))
        .andExpect(jsonPath("$.data", is(0)));

}

```



