# 1.複数のJOINの活用（グルーピングなし）
##  要件
## まず下準備に、filmテーブルから映画の一覧を取得し、好きな映画を一つ決めてください。その映画の置いてある店舗と住所を、結合(JOIN)を使って取得してください。グルーピングは不要です。(重複行は発生して構いません。)

SELECT
    f.title               AS film_title,
    s.store_id            AS store_id,
    a.address             AS address
FROM film f
INNER JOIN inventory i
    ON f.film_id = i.film_id
INNER JOIN store s
    ON i.store_id = s.store_id
INNER JOIN address a
    ON s.address_id = a.address_id
WHERE f.film_id = 79;

# 2.複数テーブルのグルーピングと集計の適用
## 要件
## payment テーブル、customer テーブル、rental テーブルを利用して、顧客IDごとの合計支払い金額とその顧客の合計レンタル回数を計算し、合計支払い金額の多い順を第1優先、レンタル回数多い順を第2優先として、上位5人の顧客ID、その支払い合計、レンタル回数を取得してください。

SELECT
    c.customer_id                    AS customer_id,
    SUM(p.amount)                    AS total_payment,
    COUNT(r.rental_id)               AS total_rentals
FROM customer c
INNER JOIN payment p
    ON c.customer_id = p.customer_id
INNER JOIN rental r
    ON c.customer_id = r.customer_id
GROUP BY
    c.customer_id
ORDER BY
    total_payment DESC,
    total_rentals DESC
LIMIT 5;