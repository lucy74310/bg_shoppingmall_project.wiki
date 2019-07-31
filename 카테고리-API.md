# 카테고리 API

### 1. 카테고리 등록

- REQUEST

  - url : /api/category/add

  - method: POST

  - parameter

    | parameter        | 이름               | 제한   | 필수여부 | 타입   |
    | ---------------- | ------------------ | ------ | -------- | ------ |
    | category_name    | 카테고리명         | 1~20자 | Y        | String |
    | category_explain | 카테고리 설명      |        | N        | String |
    | category_order   | 카테고리 순서      |        | Y        | int    |
    | upper_no         | 상위 카테고리 번호 |        | N        | Long   |

  

- RESPONSE

  - 200

  ```json
   {
    "result" : "success",
    "data" : 21, // 카테고리 no 
    "message" : null
  }
  ```

  

  - 400

  ```JSON
  {
    "result" : "fail",
    "data" : null,
    "message" : "1~20자 사이로 입력해 주세요"
  }
  ```



- 실제 동작 코드

```JAVA
@ApiOperation("카테고리 등록")
@PostMapping("/add")
public ResponseEntity<JSONResult> addCategory(
    @RequestBody @Valid CategoryVo categoryVo,
    BindingResult valid
){
	if(valid.hasErrors()) {
    	for(ObjectError err : valid.getAllErrors()) {
        	FieldError f = (FieldError) err;
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(JSONResult.fail(f.getDefaultMessage()));
        }
	}


	Long insertNo = categoryService.addCategory(categoryVo);


	return ResponseEntity.status(HttpStatus.OK)
				.body(JSONResult.success(insertNo))
}
	
```



- 테스트 코드

```JAVA
/* 카테고리추가 - 성공 */
@Rollback(true)
@Test
public void categoryAddSuccessTest() throws Exception {
    CategoryVo subCateVo1_1 = new CategoryVo("크롭티", 1);
    CategoryVo subCateVo1_2 = new CategoryVo("오버핏", 2);
    List<CategoryVo> sub_cate_list_1 = new ArrayList<CategoryVo>();
    sub_cate_list_1.add(subCateVo1_1);
    sub_cate_list_1.add(subCateVo1_2);
    CategoryVo subCateVo1 = new CategoryVo("셔츠", 1, sub_cate_list_1);
    CategoryVo subCateVo2 = new CategoryVo("블라우스", 2);
    List<CategoryVo> sub_cate_list = new ArrayList<CategoryVo>();
    sub_cate_list.add(subCateVo1);
    sub_cate_list.add(subCateVo2);

    CategoryVo categoryVo = new CategoryVo("상의", 1, sub_cate_list);
    System.out.println(categoryVo);
    						       mockMvc.perform(post("/api/category/add").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(categoryVo)))
        .andDo(print())
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.data", notNullValue()));
}	
```

```java
/* 카테고리추가 - 실패 - empty */
@Test
public void categoryAddFailEmptyTest() throws Exception {
    CategoryVo categoryVo = new CategoryVo();
    mockMvc.perform(post("/api/category/add").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(categoryVo)))
        .andDo(print())
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.message", is("1~20자 사이로 입력해 주세요")));
}	
/* 카테고리추가 - 실패 - 20자 이상 */
@Test
public void categoryAddFailLengtTest() throws Exception {
    CategoryVo categoryVo = new CategoryVo("ThisIsAccessary123456");
    mockMvc.perform(post("/api/category/add").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(categoryVo)))
        .andDo(print())
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.message", is("1~20자 사이로 입력해 주세요")));
}
```







### 2. 카테고리 수정

- REQUEST

  - url : /api/category/add

  - method: POST

  - parameter

    | parameter        | 이름               | 제한   | 필수여부 | 타입   |
    | ---------------- | ------------------ | ------ | -------- | ------ |
    | no               | 번호               |        | Y        | Long   |
    | category_name    | 카테고리명         | 1~20자 | Y        | String |
    | category_explain | 카테고리 설명      |        | N        | String |
    | category_order   | 카테고리 순서      |        | Y        | int    |
    | upper_no         | 상위 카테고리 번호 |        | N        | Long   |

  

- RESPONSE

  - 200

  ```json
  {
    "result" : "success",
    "data" : true,
    "message" : null
  }
  ```

  

  - 400

  ```JSON
  //유효성 검사 실패
  {
    "result" : "fail",
    "data" : null,
    "message" : "1~20자 사이로 입력해 주세요"
  }
  ```

  ```json
  //업데이트가 일어나지 않았을 때 
  {
    "result" : "fail",
    "data" : false,
    "message" : "수정이 되지 않았습니다."
  }
  ```

  

- 실제 동작 코드

```JAVA
@ApiOperation("카테고리 수정")
	@PostMapping("/update")
	public ResponseEntity<JSONResult> updateCategory(
			@RequestBody @Valid CategoryVo categoryVo,
			BindingResult valid
	){
		if(valid.hasErrors()) {
			for(ObjectError err : valid.getAllErrors()) {
				FieldError f = (FieldError) err;
				return ResponseEntity.status(HttpStatus.BAD_REQUEST)
						.body(JSONResult.fail(f.getDefaultMessage()));
			}
		}
		
		Boolean result = categoryService.updateCategory(categoryVo);
		if(result) {
			return ResponseEntity.status(HttpStatus.OK)
					.body(JSONResult.success(result));	
		} else {
			return ResponseEntity.status(HttpStatus.BAD_REQUEST)
					.body(JSONResult.fail("수정이 되지 않았습니다.",result));
		}
		
		
	}
	
```



- 테스트 코드

```JAVA
/* 카테고리수정 - 성공 */
@Rollback(true)
@Test
public void categoryUpdateTest() throws Exception {

    //변경시킬 vo insert
    CategoryVo categoryVo = new CategoryVo("Top", "상의카테고리입니다.");

    ResultActions resultAction =mockMvc.perform(post("/api/category/add").contentType(MediaType.APPLICATION_JSON)
                                                .content(new Gson().toJson(categoryVo)))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.data", notNullValue()));


    MvcResult result = resultAction.andReturn();
    String contentAsString = result.getResponse().getContentAsString();
    JSONResult jsonResult = new ObjectMapper().readValue(contentAsString, JSONResult.class);

    categoryVo.setNo(Long.parseLong(jsonResult.getData().toString()));

    //vo update
    categoryVo.setCategory_name("Top수정");
    mockMvc.perform(
        post("/api/category/update")
        .contentType(MediaType.APPLICATION_JSON)
        .content(new Gson().toJson(categoryVo)))
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data", is(true)));
}
```

```java
/* 카테고리수정 - 실패 - 이름 empty */
@Test
public void categoryUpdateFailEmptyTest() throws Exception {
    CategoryVo categoryVo = new CategoryVo("");
    mockMvc.perform(post("/api/category/update").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(categoryVo)))
        .andDo(print())	
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.message", is("1~20자 사이로 입력해 주세요")));
}

/* 카테고리수정 - 실패 - 이름 20자 이상 */
@Test
public void categoryUpdateFailLengtTest() throws Exception {
    CategoryVo categoryVo = new CategoryVo("ThisIsAccessary123456");
    mockMvc.perform(post("/api/category/update").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(categoryVo)))
        .andDo(print())
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.message", is("1~20자 사이로 입력해 주세요")));
}

/* 카테고리수정 - 실패 - no값이 없을때 */
@Test
public void categoryUpdateFailDBTest() throws Exception {
    CategoryVo categoryVo = new CategoryVo("testes");
    //없는 no 넣어줌
    categoryVo.setNo(1L);
    mockMvc.perform(post("/api/category/update").contentType(MediaType.APPLICATION_JSON)
                    .content(new Gson().toJson(categoryVo)))
        .andExpect(status().isBadRequest())
        .andDo(print())
        .andExpect(jsonPath("$.message", is("수정이 되지 않았습니다.")))
        .andExpect(jsonPath("$.data", is(false)));
}
```



### 3. 카테고리 삭제

- REQUEST

  - url : /api/category/delete/{no}
  - method: DELETE
  - parameter

  | parameter | 이름 | 제한 | 필수여부 | 타입 |
  | --------- | ---- | ---- | -------- | ---- |
  | no        | 번호 |      | Y        | Long |



- RESPONSE

  - 200

  ```json
  {
    "result" : "success",
    "data" : true,
    "message" : null
  }
  ```

  

  - 400

  ```JSON
   {
    "result" : "fail",
    "data" : false,
    "message" : "삭제가 되지 않았습니다."
  }
  ```



- 실제 동작 코드

```JAVA
@ApiOperation("카테고리 삭제")
@DeleteMapping("/delete/{no}")
public ResponseEntity<JSONResult> deleteCategory(
    @PathVariable("no") Long no
){

	Boolean result = categoryService.deleteCategory(no);

	if(result) {
		return ResponseEntity.status(HttpStatus.OK)
		.body(JSONResult.success(result));	
	} else {
		return ResponseEntity.status(HttpStatus.BAD_REQUEST)
		.body(JSONResult.fail("삭제가 되지 않았습니다.",result));
	}
}
```



- 테스트 코드

```JAVA
/* 카테고리 삭제 - 성공 */
@Rollback(true)
@Test
public void categoryDeleteSuccessTest() throws Exception {
    //삭제할 vo insert
    CategoryVo categoryVo = new CategoryVo("test", "test");

    ResultActions resultAction =mockMvc.perform(post("/api/category/add").contentType(MediaType.APPLICATION_JSON)
                                                .content(new Gson().toJson(categoryVo)))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.data", notNullValue()));
    MvcResult result = resultAction.andReturn();
    String contentAsString = result.getResponse().getContentAsString();
    JSONResult jsonResult = new ObjectMapper().readValue(contentAsString, JSONResult.class);

    ResultActions resultActions =
        mockMvc.perform(delete("/api/category/delete/{categoryNo}", jsonResult.getData().toString()));

    resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("success")))
        .andExpect(jsonPath("$.data", is(true)));
}
```

```java
/* 카테고리 삭제 - DB 없는 no  */

@Test
public void categoryDeleteFailTest() throws Exception {
    //없는 no 삭제 요청 
    ResultActions resultActions =
        mockMvc.perform(delete("/api/category/delete/{categoryNo}", 1L));

    resultActions
        .andExpect(status().isBadRequest())
        .andExpect(jsonPath("$.message", is("삭제가 되지 않았습니다.")))
        .andExpect(jsonPath("$.data", is(false)));
}
```



### 4. 카테고리 리스트

- REQUEST

  - url : /api/category/list
  - method: GET

  | parameter | 이름 | 제한 | 필수여부 | 타입 |
  | --------- | ---- | ---- | -------- | ---- |
  | 없음      |      |      |          |      |



- RESPONSE

  - 200

  ```json
  {
    "result" : "success",
    "data" : [ {
      "no" : 21,
      "category_name" : "상의",
      "category_explain" : null,
      "upper_no" : null,
      "category_order" : 1,
      "upper_category_name" : null,
      "upper_no2" : null,
      "sub_categories" : null,
      "flag" : null
    }, {
      "no" : 22,
      "category_name" : "셔츠",
      "category_explain" : null,
      "upper_no" : 21,
      "category_order" : 1,
      "upper_category_name" : null,
      "upper_no2" : null,
      "sub_categories" : null,
      "flag" : null
    }, {
      "no" : 23,
      "category_name" : "크롭티",
      "category_explain" : null,
      "upper_no" : 22,
      "category_order" : 1,
      "upper_category_name" : null,
      "upper_no2" : null,
      "sub_categories" : null,
      "flag" : null
    }, {
      "no" : 24,
      "category_name" : "오버핏",
      "category_explain" : null,
      "upper_no" : 22,
      "category_order" : 2,
      "upper_category_name" : null,
      "upper_no2" : null,
      "sub_categories" : null,
      "flag" : null
    }, {
      "no" : 25,
      "category_name" : "블라우스",
      "category_explain" : null,
      "upper_no" : 21,
      "category_order" : 2,
      "upper_category_name" : null,
      "upper_no2" : null,
      "sub_categories" : null,
      "flag" : null
    } ],
    "message" : null
  }
  ```

  

  - 400

  ```JSON
   {
    "result" : "fail",
    "data" : null,
    "message" : "등록된 카테고리가 없습니다."
  }
  ```



- 실제 동작 코드

```JAVA
@ApiOperation("카테고리 리스트")
@GetMapping("/list")
public ResponseEntity<JSONResult> getCategoryList(){

    List<CategoryVo> list = categoryService.getList();
    if(list.size() == 0 || list == null) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(JSONResult.fail("등록된 카테고리가 없습니다."));
    }
    return ResponseEntity.status(HttpStatus.OK)
        .body(JSONResult.success(list));
}

```



- 테스트 코드

```JAVA
/*카테고리 목록 */
@Ignore
@Test
public void categoryListTest() throws Exception {
    ResultActions resultActions =
        mockMvc.perform(get("/api/category/list"));

    resultActions
        .andExpect(status().isOk())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("success")));

}

/*카테고리 목록 없을 경우 : category table delete 해 준 후  */
@Test
public void categoryListFailTest() throws Exception {
    ResultActions resultActions =
        mockMvc.perform(get("/api/category/list"));

    resultActions
        .andExpect(status().isBadRequest())
        .andDo(print())
        .andExpect(jsonPath("$.result", is("fail")));

}
```

