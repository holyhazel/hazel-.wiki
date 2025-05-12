Welcome to the hazel- wiki!
SQL을 활용하면 데이터를 효과적으로 조회하고 정렬하며, 여러 조건을 적용하여 원하는 데이터를 추출할 수 있습니다.  
이번 2주차 수업에서는 기본 SQL 구조를 복습하고, 숫자 계산, 정렬, GROUP BY 활용법까지 익혔습니다.


1. SQL의 기본 구조 복습  
SQL 문은 데이터베이스에서 원하는 정보를 가져오기 위한 언어입니다. 주요 구문은 다음과 같습니다:

SELECT 컬럼명  -- 조회할 데이터 선택
FROM 테이블명  -- 조회할 테이블 지정
WHERE 조건  -- 조건 적용
GROUP BY 컬럼명  -- 범주별 연산 수행
ORDER BY 컬럼명  -- 정렬 기준 설정
```

WHERE 절을 활용하면 특정 조건을 적용하여 데이터를 필터링할 수 있습니다.

---

2. 엑셀 대신 SQL로 숫자 계산하기  
SQL에서는 다음과 같은 연산을 직접 수행할 수 있습니다:

| SUM(컬럼) | 합계 계산 |
| AVG(컬럼) | 평균 계산 |
| COUNT(컬럼) | 데이터 개수 계산 |
| MIN(컬럼) | 최솟값 추출 |
| MAX(컬럼) | 최댓값 추출 |

실습 예제: 상품 준비시간의 합계와 평균 구하기

SELECT SUM(food_preparation_time) AS total_time,
       AVG(delivery_time) AS avg_delivery_time
FROM food_orders;


SUM()과 AVG()를 활용하여 전체 합계와 평균을 손쉽게 구할 수 있습니다.


3. WHERE 절을 이용하여 원하는 데이터 조회하기  
조건을 적용하면 특정 데이터만 추출할 수 있습니다.

실습 예제: 주문 금액이 30,000원 이상인 주문건의 개수 구하기

SELECT COUNT(order_id) AS count_of_orders
FROM food_orders
WHERE price >= 30000;

WHERE price >= 30000을 적용해 30,000원 이상 주문을 필터링합니다.
 

4. GROUP BY를 활용하여 범주별 연산하기  
같은 그룹의 데이터를 묶어 연산할 수 있습니다.

실습 예제: 음식 종류별 주문 금액 합계

SELECT cuisine_type, SUM(price) AS sum_of_price
FROM food_orders
GROUP BY cuisine_type;


GROUP BY를 사용하면 음식 종류별 주문 금액의 합계를 구할 수 있습니다.

5. ORDER BY를 활용하여 데이터 정렬하기  
조회한 데이터를 원하는 순서로 정렬할 수 있습니다.

실습 예제: 음식점별 주문 금액 최댓값을 내림차순 정렬

SELECT restaurant_name, MAX(price) AS max_order_price
FROM food_orders
GROUP BY restaurant_name
ORDER BY max_order_price DESC;
```

ORDER BY max_order_price DESC로 최댓값 기준 내림차순 정렬을 수행합니다.