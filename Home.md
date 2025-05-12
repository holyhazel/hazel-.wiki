<h1>SQL을 활용한 데이터 조회 및 정렬</h1><p><span>이번 2주차 수업에서는 SQL의 기본 구조를 복습하고, 숫자 계산, 정렬, 그리고 <code>GROUP BY</code> 활용법을 익혔습니다.</span></p><h2>1. SQL 기본 구조 복습</h2><p><span>SQL 문은 데이터베이스에서 원하는 정보를 가져오기 위한 언어입니다. 주요 구문은 다음과 같습니다:</span></p><div><div><span>sql</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>SELECT</span></span><span> </span><span>컬럼명 </span><span><span>-- 조회할 데이터 선택</span></span><span>
</span><span><span>FROM</span></span><span> </span><span>테이블명 </span><span><span>-- 조회할 테이블 지정</span></span><span>
</span><span><span>WHERE</span></span><span> </span><span>조건 </span><span><span>-- 조건 적용</span></span><span>
</span><span><span>GROUP</span></span><span> </span><span><span>BY</span></span><span> </span><span>컬럼명 </span><span><span>-- 범주별 연산 수행</span></span><span>
</span><span><span>ORDER</span></span><span> </span><span><span>BY</span></span><span> </span><span>컬럼명 </span><span><span>-- 정렬 기준 설정</span></span><span>
</span></code></pre></div></div></div><p><span><code>WHERE</code> 절을 활용하면 특정 조건을 적용하여 데이터를 필터링할 수 있습니다.</span></p><div></div><h2>2. 엑셀 대신 SQL로 숫자 계산하기</h2><p><span>SQL에서는 다음과 같은 연산을 직접 수행할 수 있습니다:</span></p><div><div>
함수 | 설명
-- | --
SUM(컬럼) | 합계 계산
AVG(컬럼) | 평균 계산
COUNT(컬럼) | 데이터 개수 계산
MIN(컬럼) | 최솟값 추출
MAX(컬럼) | 최댓값 추출

</div><div></div></div><h3>📌 실습 예제: 상품 준비시간의 합계와 평균 구하기</h3><div><div><span>sql</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>SELECT</span></span><span> </span><span><span>SUM</span></span><span>(food_preparation_time) </span><span><span>AS</span></span><span> </span><span>total_time, 
       </span><span><span>AVG</span></span><span>(delivery_time) </span><span><span>AS</span></span><span> </span><span>avg_delivery_time 
</span><span><span>FROM</span></span><span> </span><span>food_orders;
</span></code></pre></div></div></div><p><span><code>SUM()</code>과 <code>AVG()</code>를 활용하여 전체 합계와 평균을 손쉽게 구할 수 있습니다.</span></p><div></div><h2>3. WHERE 절을 이용하여 원하는 데이터 조회하기</h2><p><span>조건을 적용하면 특정 데이터만 추출할 수 있습니다.</span></p><h3>📌 실습 예제: 주문 금액이 30,000원 이상인 주문건의 개수 구하기</h3><div><div><span>sql</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>SELECT</span></span><span> </span><span><span>COUNT</span></span><span>(order_id) </span><span><span>AS</span></span><span> </span><span>count_of_orders 
</span><span><span>FROM</span></span><span> </span><span>food_orders 
</span><span><span>WHERE</span></span><span> </span><span>price </span><span><span>&gt;=</span></span><span> </span><span><span>30000</span></span><span>;
</span></code></pre></div></div></div><p><span><code>WHERE price &gt;= 30000</code>을 적용해 30,000원 이상 주문을 필터링합니다.</span></p><div></div><h2>4. GROUP BY를 활용하여 범주별 연산하기</h2><p><span>같은 그룹의 데이터를 묶어 연산할 수 있습니다.</span></p><h3>📌 실습 예제: 음식 종류별 주문 금액 합계</h3><div><div><span>sql</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>SELECT</span></span><span> </span><span>cuisine_type, </span><span><span>SUM</span></span><span>(price) </span><span><span>AS</span></span><span> </span><span>sum_of_price 
</span><span><span>FROM</span></span><span> </span><span>food_orders 
</span><span><span>GROUP</span></span><span> </span><span><span>BY</span></span><span> </span><span>cuisine_type;
</span></code></pre></div></div></div><p><span><code>GROUP BY</code>를 사용하면 음식 종류별 주문 금액의 합계를 구할 수 있습니다.</span></p><div></div><h2>5. ORDER BY를 활용하여 데이터 정렬하기</h2><p><span>조회한 데이터를 원하는 순서로 정렬할 수 있습니다.</span></p><h3>📌 실습 예제: 음식점별 주문 금액 최댓값을 내림차순 정렬</h3><div><div><span>sql</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>SELECT</span></span><span> </span><span>restaurant_name, </span><span><span>MAX</span></span><span>(price) </span><span><span>AS</span></span><span> </span><span>max_order_price 
</span><span><span>FROM</span></span><span> </span><span>food_orders 
</span><span><span>GROUP</span></span><span> </span><span><span>BY</span></span><span> </span><span>restaurant_name 
</span><span><span>ORDER</span></span><span> </span><span><span>BY</span></span><span> </span><span>max_order_price </span><span><span>DESC</span></span><span>;
</span></code></pre></div></div></div><p><span><code>ORDER BY max_order_price DESC</code>로 최댓값 기준 내림차순 정렬을 수행합니다</span></p>