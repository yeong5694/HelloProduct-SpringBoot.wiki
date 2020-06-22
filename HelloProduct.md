# HelloProduct 
 
### 1. Retrieve/Get(GET) <br>
 - #### Get full list of products <br>
   http://localhost:9090/api/v1/products
![fullList](https://user-images.githubusercontent.com/43260893/85282205-4e653000-b4c6-11ea-9084-3f2dd1cf408d.PNG)
![fullList2](https://user-images.githubusercontent.com/43260893/85282206-502ef380-b4c6-11ea-8ea1-d533069ebc7e.PNG)

 - #### Get details of products with id=N <br>
   http://localhost:9090/api/v1/products/{id}
<br> <4번째 product 조회>
![reviewId4](https://user-images.githubusercontent.com/43260893/85281240-997e4380-b4c4-11ea-8d59-3f112b63621e.PNG)

 - #### Fetch all products of a category <br>
   http://localhost:9090/api/v1/products/category/{category}
<br> <먹거리 category인 product>
![reviewCategory1](https://user-images.githubusercontent.com/43260893/85281669-612b3500-b4c5-11ea-8dba-c1bdc665e180.PNG)
![reviewCategory2](https://user-images.githubusercontent.com/43260893/85281676-638d8f00-b4c5-11ea-8057-88cbc4b8bab3.PNG)

#### &nbsp; - postman을 이용하여 url을 실행할 때 url에 한글이 들어가는 경우 깨지기 때문에 pm.environment.set("category", encodeURI("먹거리"))을 이용하여 Request를 수행하였다.

### 2. Create/Add(POST):create new product
 - http://localhost:9090/api/v1/products
![create](https://user-images.githubusercontent.com/43260893/85282802-55d90900-b4c7-11ea-8a2c-24cb27f12f05.PNG)
<br> <착즙기 추가후 product 조회>
![createReview](https://user-images.githubusercontent.com/43260893/85282810-57a2cc80-b4c7-11ea-9683-762f8a16d3f6.png)

3. Update(PUT) : modify values of product with id=N
 - http://localhost:9090/api/v1/products/{id}
<br> <8번의 휴대폰 정보 수정>

4. Delte(DELETE) : delete product with id=N
- http://localhost:9090/api/v1/products/{id}
