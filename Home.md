# HelloProduct 
 
### 1. Retrieve/Get(GET) <br>
 - #### Get full list of products <br>
   http://localhost:9090/api/v1/products
![fullList](https://user-images.githubusercontent.com/43260893/85280945-21b01900-b4c4-11ea-9a87-f16180cca35e.PNG)
![fullList2](https://user-images.githubusercontent.com/43260893/85280949-24127300-b4c4-11ea-8ad0-15879da02298.PNG)

 - #### Get details of products with id=N <br>
   http://localhost:9090/api/v1/products/{id}
<br> <4번째 product 조회>
![reviewId4](https://user-images.githubusercontent.com/43260893/85281240-997e4380-b4c4-11ea-8d59-3f112b63621e.PNG)

 - #### Fetch all products of a category <br>
   http://localhost:9090/api/v1/products/category/{category}
<br> <먹거리 category인 product>
![reviewCategory1](https://user-images.githubusercontent.com/43260893/85281669-612b3500-b4c5-11ea-8dba-c1bdc665e180.PNG)
![reviewCategory2](https://user-images.githubusercontent.com/43260893/85281676-638d8f00-b4c5-11ea-8057-88cbc4b8bab3.PNG)

#### postman을 이용하여 url을 실행할 때 url에 한글이 들어가는 경우 깨지기 때문에 pm.environment.set("category", encodeURI("먹거리"))을 이용하여 Request를 수행하였다.

### 2. Create/Add(POST):create new product
 - http://localhost:9090/api/v1/products

3. Update(PUT) : modify values of product with id=N
 - http://localhost:9090/api/v1/products/{id}

4. Delte(DELETE) : delete product with id=N
- http://localhost:9090/api/v1/products/{id}
