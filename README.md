# University Management System (Case 02 — PostgreSQL)

Бұл жоба — **Case 02: UNIVERSITY MANAGEMENT SYSTEM (Университетті басқару жүйесі)** кейсі бойынша студенттер, оқытушылар, оқу үлгерімі, сабаққа қатысу және оқу ақысын басқаруға арналған дерекқор жобасы.

## Жоба құрылымы

- `database/`
  - [01_create_tables.sql](database/01_create_tables.sql) — 16 өзара байланысты кестені құру.
  - [02_insert_data.sql](database/02_insert_data.sql) — тест деректерін енгізу (`INSERT INTO`).
  - [03_constraints.sql](database/03_constraints.sql) — шектеулер туралы түсініктеме және қосымша индекстер.
- `queries/`
  - [01_basic_queries.sql](queries/01_basic_queries.sql) — базалық `SELECT`, `DISTINCT`, `ORDER BY`, `LIMIT` сұраныстары.
  - [02_filtering.sql](queries/02_filtering.sql) — `WHERE`, `IN`, `BETWEEN`, `AND`, `OR`, `NOT` арқылы сүзу.
  - [03_aggregation.sql](queries/03_aggregation.sql) — `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`.
  - [04_joins.sql](queries/04_joins.sql) — `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`.
  - [05_case_update_delete.sql](queries/05_case_update_delete.sql) — `CASE`, `UPDATE`, `DELETE`, `ALTER TABLE`, `DROP TABLE`, `ROLLBACK`.
  - [06_business_analysis.sql](queries/06_business_analysis.sql) — GPA, академиялық қарыз, оқытушы жүктемесі, сабаққа қатысу және төлемдер.
- `docs/` — [жоба сипаттамасы](docs/project_brief.md), [дерекқор құжаттамасы](docs/database_documentation.md), [ERD](docs/erd.png), [техникалық құжаттама](docs/technical_documentation.pdf), [қорытынды есеп](docs/final_report.pdf).
- `results/` — [талдау қорытындысы](results/analysis_summary.md), [сұраныс нәтижелері](results/query_results/), [орындау есебі](results/execution_results.pdf).
- `presentation/` — [жобаны қорғауға арналған презентация](presentation/final_presentation.pdf).

## Дерекқор туралы

Жобада 16 кесте, 150 студент, 30 оқытушы, 30 пән, 600 пәнге тіркелу жазбасы және 600 баға бар. Деректер тұтастығы `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK` және `DEFAULT` арқылы қамтамасыз етіледі.

## Негізгі талдау нәтижелері

- Сабаққа қатысу: 85,83%.
- Есептелген оқу ақысы: 56 250 000.
- Төленген оқу ақысы: 27 000 000.
- Өтпеген емтихандар: 98.

## Іске қосу реті

1. pgAdmin 4 ішінде `CREATE DATABASE university_case2;` командасын орындаңыз.
2. Жаңа базаға қосылып, `database/01_create_tables.sql` файлын орындаңыз.
3. `database/02_insert_data.sql` файлын орындаңыз.
4. `database/03_constraints.sql` файлын орындаңыз.
5. `queries/` бумасындағы SQL файлдарды ретімен іске қосыңыз.

**Ескерту:** деректер жасанды, нақты студенттерге тиесілі емес. SQL нәтижелері SQLite 3 ортасында тексерілген, PostgreSQL серверінде тексерілмеген. GPA бағалау шкаласы — жобалық үлгі. 05-файлдағы өзгерістер `ROLLBACK` арқылы қайтарылады.
