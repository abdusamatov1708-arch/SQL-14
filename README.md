# SQL-14
-- 1. DATABASE SCHEMA DESIGN
CREATE TABLE kategoriyalar (
    id SERIAL PRIMARY KEY,
    nomi VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE mahsulotlar (
    id SERIAL PRIMARY KEY,
    kategoriya_id INT NOT NULL,
    nomi VARCHAR(150) NOT NULL,
    narxi NUMERIC(12, 2) NOT NULL CHECK (narxi > 0),
    stok INT NOT NULL CHECK (stok >= 0),
    CONSTRAINT fk_mahsulot_kategoriya FOREIGN KEY (kategoriya_id) REFERENCES kategoriyalar(id) ON DELETE RESTRICT
);

CREATE TABLE mijozlar (
    id SERIAL PRIMARY KEY,
    ism_sharif VARCHAR(150) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    telefon VARCHAR(20) NOT NULL
);

CREATE TABLE buyurtmalar (
    id SERIAL PRIMARY KEY,
    mijoz_id INT NOT NULL,
    buyurtma_vaqti TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    holati VARCHAR(30) NOT NULL DEFAULT 'Yangi' CHECK (holati IN ('Yangi', 'Yetkazildi', 'Bekor qilindi')),
    CONSTRAINT fk_buyurtma_mijoz FOREIGN KEY (mijoz_id) REFERENCES mijozlar(id) ON DELETE CASCADE
);

CREATE TABLE buyurtma_elementlari (
    id SERIAL PRIMARY KEY,
    buyurtma_id INT NOT NULL,
    mahsulot_id INT NOT NULL,
    miqdori INT NOT NULL CHECK (miqdori > 0),
    birlik_narxi NUMERIC(12, 2) NOT NULL CHECK (birlik_narxi > 0),
    CONSTRAINT fk_element_buyurtma FOREIGN KEY (buyurtma_id) REFERENCES buyurtmalar(id) ON DELETE CASCADE,
    CONSTRAINT fk_element_mahsulot FOREIGN KEY (mahsulot_id) REFERENCES mahsulotlar(id) ON DELETE RESTRICT
);

-- 2. INDEXES
CREATE INDEX idx_mahsulotlar_kategoriya ON mahsulotlar(kategoriya_id);
CREATE INDEX idx_buyurtmalar_mijoz ON buyurtmalar(mijoz_id);
CREATE INDEX idx_buyurtmalar_vaqt ON buyurtmalar(buyurtma_vaqti);
CREATE INDEX idx_elementlar_buyurtma ON buyurtma_elementlari(buyurtma_id);
CREATE INDEX idx_elementlar_mahsulot ON buyurtma_elementlari(mahsulot_id);

-- 3. TRANSACTION WITH DATA
BEGIN;

INSERT INTO kategoriyalar (nomi) VALUES
('Elektronika'), ('Kiyim-kechak'), ('Kitoblar'), ('Gamer jihozlari'), ('Maishiy texnika');

INSERT INTO mahsulotlar (kategoriya_id, nomi, narxi, stok) VALUES
(1, 'iPhone 15 Pro', 1200.00, 10),
(1, 'Samsung Galaxy S24', 1000.00, 15),
(1, 'AirPods Pro 2', 250.00, 30),
(2, 'Futbolka Nike', 35.00, 50),
(2, 'Hudi Adidas', 65.00, 25),
(2, 'Krossovka Puma', 90.00, 20),
(3, 'Clean Code', 45.00, 15),
(3, 'SQL asoslari', 30.00, 40),
(3, 'Grokking Algorithms', 40.00, 12),
(4, 'Rapoo VT9PRO Mouse', 50.00, 25),
(4, 'A4 Bloody B500 Keyboard', 45.00, 18),
(4, 'Gaming Monitor 144Hz', 220.00, 8),
(5, 'Kofe moshina', 350.00, 5),
(5, 'Mikroto''lqinli pech', 120.00, 10),
(5, 'Blender', 60.00, 15),
(1, 'Sotilmaydigan Noutbuk', 800.00, 5);

INSERT INTO mijozlar (ism_sharif, email, telefon) VALUES
('Ali Valiyev', 'ali@mail.com', '+998901234567'),
('Olim Hakimov', 'olim@mail.com', '+998912345678'),
('Anvar Karimov', 'anvar@mail.com', '+998933456789'),
('Zilola Umarova', 'zilola@mail.com', '+998944567890'),
('Sardor Rahimov', 'sardor@mail.com', '+998955678901'),
('Madina Tosheva', 'madina@mail.com', '+998976789012'),
('Jasur Ahrorov', 'jasur@mail.com', '+998997890123'),
('Bobur Mansurov', 'bobur@mail.com', '+998988901234'),
('Xarid qilmagan mijoz', 'ghost@mail.com', '+998900000000');

INSERT INTO buyurtmalar (mijoz_id, buyurtma_vaqti, holati) VALUES
(1, '2026-04-10 10:00:00+05', 'Yetkazildi'),
(2, '2026-04-15 14:30:00+05', 'Yetkazildi'),
(3, '2026-04-20 18:15:00+05', 'Yetkazildi'),
(4, '2026-05-02 09:00:00+05', 'Yetkazildi'),
(5, '2026-05-12 11:45:00+05', 'Yetkazildi'),
(1, '2026-05-25 16:20:00+05', 'Yetkazildi'),
(6, '2026-06-01 13:10:00+05', 'Yetkazildi'),
(7, '2026-06-10 15:00:00+05', 'Yetkazildi'),
(2, '2026-06-14 17:40:00+05', 'Yetkazildi'),
(3, '2026-06-18 10:25:00+05', 'Yetkazildi'),
(8, '2026-06-22 12:00:00+05', 'Yetkazildi'),
(4, '2026-06-25 14:15:00+05', 'Yetkazildi'),
(5, '2026-06-28 19:30:00+05', 'Yetkazildi'),
(1, '2026-06-30 11:00:00+05', 'Yangi'),
(2, '2026-06-30 22:00:00+05', 'Bekor qilindi');

INSERT INTO buyurtma_elementlari (buyurtma_id, mahsulot_id, miqdori, birlik_narxi) VALUES
(1, 1, 1, 1200.00), (1, 10, 1, 50.00),
(2, 2, 1, 1000.00), (2, 3, 1, 250.00),
(3, 11, 2, 45.00), (3, 7, 1, 45.00),
(4, 4, 3, 35.00), (4, 5, 1, 65.00),
(5, 13, 1, 350.00),
(6, 12, 1, 220.00), (6, 10, 1, 50.00),
(7, 1, 1, 1200.00), (7, 6, 2, 90.00),
(8, 2, 1, 1000.00),
(9, 8, 2, 30.00), (9, 9, 1, 40.00),
(10, 14, 1, 1200.00),
(11, 15, 2, 60.00),
(12, 4, 1, 35.00),
(13, 10, 1, 50.00), (13, 11, 1, 45.00),
(14, 1, 1, 1200.00), (14, 3, 2, 250.00),
(15, 2, 1, 1000.00);

COMMIT;

-- 4. SALES ANALYSIS
SELECT SUM(miqdori * birlik_narxi) AS jami_daromad 
FROM buyurtma_elementlari be
JOIN buyurtmalar b ON be.buyurtma_id = b.id
WHERE b.holati != 'Bekor qilindi';

SELECT m.nomi, SUM(be.miqdori) AS sotilgan_soni, SUM(be.miqdori * be.birlik_narxi) AS jami_summa
FROM buyurtma_elementlari be
JOIN mahsulotlar m ON be.mahsulot_id = m.id
JOIN buyurtmalar b ON be.buyurtma_id = b.id
WHERE b.holati != 'Bekor qilindi'
GROUP BY m.nomi
ORDER BY jami_summa DESC
LIMIT 5;

SELECT k.nomi AS kategoriya_nomi, SUM(be.miqdori * be.birlik_narxi) AS kategoriya_daromadi
FROM buyurtma_elementlari be
JOIN mahsulotlar m ON be.mahsulot_id = m.id
JOIN kategoriyalar k ON m.kategoriya_id = k.id
JOIN buyurtmalar b ON be.buyurtma_id = b.id
WHERE b.holati != 'Bekor qilindi'
GROUP BY k.nomi
ORDER BY kategoriya_daromadi DESC;

SELECT m.ism_sharif, COUNT(DISTINCT b.id) AS buyurtmalar_soni, SUM(be.miqdori * be.birlik_narxi) AS jami_harid
FROM buyurtmalar b
JOIN buyurtma_elementlari be ON b.id = be.buyurtma_id
JOIN mijozlar m ON b.mijoz_id = m.id
WHERE b.holati != 'Bekor qilindi'
GROUP BY m.ism_sharif
ORDER BY jami_harid DESC
LIMIT 1;

SELECT TO_CHAR(b.buyurtma_vaqti, 'YYYY-MM') AS oy, SUM(be.miqdori * be.birlik_narxi) AS oylik_savdo
FROM buyurtmalar b
JOIN buyurtma_elementlari be ON b.id = be.buyurtma_id
WHERE b.holati != 'Bekor qilindi'
GROUP BY TO_CHAR(b.buyurtma_vaqti, 'YYYY-MM')
ORDER BY oy;

-- 5. COMPLEX QUERIES
SELECT kategoriya_nomi, mahsulot_nomi, narxi FROM (
    SELECT k.nomi AS kategoriya_nomi, m.nomi AS mahsulot_nomi, m.narxi,
           ROW_NUMBER() OVER(PARTITION BY m.kategoriya_id ORDER BY m.narxi DESC) as rn
    FROM mahsulotlar m
    JOIN kategoriyalar k ON m.kategoriya_id = k.id
) t WHERE rn = 1;

SELECT m.ism_sharif, COUNT(b.id) AS xaridlar_soni,
       CASE WHEN COUNT(b.id) > 1 THEN 'Takroriy mijoz' ELSE 'Bir marta xarid qilgan' END AS status
FROM mijozlar m
JOIN buyurtmalar b ON m.id = b.mijoz_id
GROUP BY m.ism_sharif;

SELECT DISTINCT m1.nomi AS mahsulot_1, m2.nomi AS mahsulot_2, COUNT(*) AS birgalikda_sotilgan
FROM buyurtma_elementlari be1
JOIN buyurtma_elementlari be2 ON be1.buyurtma_id = be2.buyurtma_id AND be1.mahsulot_id < be2.mahsulot_id
JOIN mahsulotlar m1 ON be1.mahsulot_id = m1.id
JOIN mahsulotlar m2 ON be2.mahsulot_id = m2.id
GROUP BY m1.nomi, m2.nomi
ORDER BY birgalikda_sotilgan DESC;

WITH oylik_daromad AS (
    SELECT TO_CHAR(b.buyurtma_vaqti, 'YYYY-MM') AS oy, SUM(be.miqdori * be.birlik_narxi) AS jami
    FROM buyurtmalar b
    JOIN buyurtma_elementlari be ON b.id = be.buyurtma_id
    WHERE b.holati != 'Bekor qilindi'
    GROUP BY TO_CHAR(b.buyurtma_vaqti, 'YYYY-MM')
)
SELECT oy, jami, 
       LAG(jami) OVER (ORDER BY oy) AS utgan_oy_jami,
       ROUND(((jami - LAG(jami) OVER (ORDER BY oy)) / LAG(jami) OVER (ORDER BY oy)) * 100, 2) AS osish_foizi
FROM oylik_daromad;

SELECT m.nomi FROM mahsulotlar m
LEFT JOIN buyurtma_elementlari be ON m.id = be.mahsulot_id
WHERE be.id IS NULL;

-- 6. EXPLAIN ANALYZE
EXPLAIN ANALYZE
SELECT m.ism_sharif, SUM(be.miqdori * be.birlik_narxi) FROM mijozlar m
JOIN buyurtmalar b ON m.id = b.mijoz_id
JOIN buyurtma_elementlari be ON b.id = be.buyurtma_id
GROUP BY m.ism_sharif;

EXPLAIN ANALYZE
SELECT k.nomi, SUM(be.miqdori * be.birlik_narxi) FROM kategoriyalar k
JOIN mahsulotlar m ON k.id = m.kategoriya_id
JOIN buyurtma_elementlari be ON m.id = be.mahsulot_id
GROUP BY k.nomi;

-- 7. CTE OPTIMIZATION
EXPLAIN ANALYZE
WITH buyurtma_daromad AS (
    SELECT buyurtma_id, SUM(miqdori * birlik_narxi) AS summa 
    FROM buyurtma_elementlari 
    GROUP BY buyurtma_id
),
mijoz_filtr AS (
    SELECT id, ism_sharif FROM mijozlar
)
SELECT m.ism_sharif, SUM(bd.summa) AS jami_xarid
FROM buyurtmalar b
JOIN buyurtma_daromad bd ON b.id = bd.buyurtma_id
JOIN mijoz_filtr m ON b.mijoz_id = m.id
WHERE b.holati != 'Bekor qilindi'
GROUP BY m.ism_sharif;

-- 8. BONUS: RFM SEGMENTATION
WITH rfm_asos AS (
    SELECT mijoz_id,
           EXTRACT(DAY FROM ('2026-07-01 00:00:00+05'::TIMESTAMPTZ - MAX(buyurtma_vaqti))) AS recency,
           COUNT(id) AS frequency,
           SUM( (SELECT SUM(miqdori * birlik_narxi) FROM buyurtma_elementlari WHERE buyurtma_id = buyurtmalar.id) ) AS monetary
    FROM buyurtmalar
    WHERE holati != 'Bekor qilindi'
    GROUP BY mijoz_id
),
rfm_skor AS (
    SELECT mijoz_id, recency, frequency, monetary,
           NTILE(5) OVER (ORDER BY recency ASC) AS r,
           NTILE(5) OVER (ORDER BY frequency DESC) AS f,
           NTILE(5) OVER (ORDER BY monetary DESC) AS m
    FROM rfm_asos
)
SELECT m.ism_sharif, r, f, m,
       CASE 
           WHEN r >= 4 AND f >= 4 AND m >= 4 THEN 'Top klub (Sodiq va Ko''p xaridor)'
           WHEN r <= 2 AND f >= 3 THEN 'Yo''qotish xavfidagi faollar'
           WHEN r >= 4 AND f <= 2 THEN 'Yangi umidli mijoz'
           ELSE 'Klassik o''rta qatlam'
       END AS mijoz_segmenti
FROM rfm_skor rs
JOIN mijozlar m ON rs.mijoz_id = m.id;
