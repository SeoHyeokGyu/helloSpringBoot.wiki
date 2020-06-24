
Welcome to the helloSpringBoot wiki!
## 서혁규 
<!-- Markdown -->
[TOC]

* Database 이름: helloProductDB-학번, 예) helloProductDB-191111 

* Product Table 이름: productTable

* data.sql를 이용하여 미리 10개 이상의 Product 생성

* Spring Security 기능은 사용하지 않음

* Postman을 활용하여 API 요청 및 응답 메시지를 보일 것

***

1) Main URL: http://localhost:9090/api/v1/ 
2) API method
[https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/java/kr/ac/hansung/cse/controller/ProductController.java](controller)
- Create/Add(POST): create new product
* POST http://localhost:9090/api/v1/products
![7](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%206.16.32.png)
- Retrieve/Get (GET): 
* Get full list of products: http://localhost: 9090/api/v1/products
![4](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%203.21.33.png)
* Get details of products with id=N: http://localhost:9090/api/v1/products/{id} 
![5](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%203.23.32.png)
* Fetch all products of a category: http://localhost:9090/api/v1/products/category/{category}
![6](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%204.08.17.png)
- Update (PUT): modify values of product with id=N 
8 PUT http://localhost:9090/api/v1/products/{id}
![8](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%206.16.45.png)
- Delete (DELETE): delete product with id=N
* DELETE http://localhost:9090/api/v1/products/{id}
![9](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%207.20.08.png)
***

Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡쳐해서 보여라.
![1](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%203.01.19.png)
![2](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%203.01.48.png)
![3](https://github.com/SeoHyeokGyu/helloSpringBoot/blob/master/src/main/resources/screenshot/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202020-06-24%20%EC%98%A4%ED%9B%84%203.01.57.png)
