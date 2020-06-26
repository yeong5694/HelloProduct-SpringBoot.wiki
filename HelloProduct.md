### 1. Retrieve/Get(GET) <br>
 - #### Get full list of products <br>
   http://localhost:9090/api/v1/products
![fullList](https://user-images.githubusercontent.com/43260893/85282205-4e653000-b4c6-11ea-9084-3f2dd1cf408d.PNG)
![fullList2](https://user-images.githubusercontent.com/43260893/85282206-502ef380-b4c6-11ea-8ea1-d533069ebc7e.PNG)

 - #### Get details of products with id=N <br>
   http://localhost:9090/api/v1/products/{id}
<br> <id값이 4인 product 조회>
![reviewId4](https://user-images.githubusercontent.com/43260893/85281240-997e4380-b4c4-11ea-8d59-3f112b63621e.PNG)

 - #### Fetch all products of a category <br>
   http://localhost:9090/api/v1/products/category/{category}
<br> <먹거리 category인 product>
![reviewCategory1](https://user-images.githubusercontent.com/43260893/85281669-612b3500-b4c5-11ea-8dba-c1bdc665e180.PNG)
![reviewCategory2](https://user-images.githubusercontent.com/43260893/85281676-638d8f00-b4c5-11ea-8057-88cbc4b8bab3.PNG)

#### &nbsp; - postman을 이용하여 Request를 요청할 때 url에 한글이 들어가는 경우 한글이 깨져서 제대로 조회가 이루어지지 않았다. 그래서 Pre-requestScript에 pm.environment.set("category", encodeURI("먹거리"))을 추가하여 Request를 수행하였다.
<br>

### 2. Create/Add(POST):create new product
 - http://localhost:9090/api/v1/products
![create](https://user-images.githubusercontent.com/43260893/85282802-55d90900-b4c7-11ea-8a2c-24cb27f12f05.PNG)
<br> <착즙기 product 추가 후 product 조회>
![createReview](https://user-images.githubusercontent.com/43260893/85282810-57a2cc80-b4c7-11ea-9683-762f8a16d3f6.png)
#### &nbsp; - id 11번으로 착즙기 관련 정보들이 추가된 것을 확인할 수 있다.
<br>

### 3. Update(PUT) : modify values of product with id=N
 - http://localhost:9090/api/v1/products/{id}
<br> <id값이 8번인 휴대폰 정보 수정>
![update](https://user-images.githubusercontent.com/43260893/85283542-853c4580-b4c8-11ea-958f-27ff0dbf8f23.PNG)
<br><id값이 8번인 휴대폰의 price, unitInStock, description 수정 후 product 조회>
![updateReview](https://user-images.githubusercontent.com/43260893/85283551-866d7280-b4c8-11ea-87bb-43b260a4e4c0.png)
<br>

### 4. Delte(DELETE) : delete product with id=N
- http://localhost:9090/api/v1/products/{id}
<br> <id값이 5인 전자레인지 정보를 삭제>
![delete](https://user-images.githubusercontent.com/43260893/85284257-d3057d80-b4c9-11ea-9735-658c52b6a88d.PNG)
![deleteReview](https://user-images.githubusercontent.com/43260893/85284268-d567d780-b4c9-11ea-9b89-b2ff64b59a02.png)
#### &nbsp; - id 값이 5인 product 정보가 삭제된 것을 확인할 수 있다.

### 5. Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라.
- http://localhost:9090/actuator/mappings
![actuator1](https://user-images.githubusercontent.com/43260893/85846062-36e8b880-b7e0-11ea-9963-e971fe8db47e.PNG)
![actuator2](https://user-images.githubusercontent.com/43260893/85846093-45cf6b00-b7e0-11ea-972b-009129952d67.PNG)
![actuator3](https://user-images.githubusercontent.com/43260893/85846101-4a941f00-b7e0-11ea-8bdf-da2d1fca7d0d.PNG)
![actuator4](https://user-images.githubusercontent.com/43260893/85846107-4e27a600-b7e0-11ea-8726-7511e47c5941.PNG)

