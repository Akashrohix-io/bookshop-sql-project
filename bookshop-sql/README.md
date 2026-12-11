# Bookshop Sales Analysis

You’re helping a small online bookshop review four months of sales. Use SQLite to check orders, identify repeat customers, and explain how sales changed from January through April 2025. Each exercise gives you a result to produce and a checkpoint for checking your work.

## Get started

Open `bookshop.db` in a SQLite editor and use its query panel. With the SQLite command-line program, run these commands from the extracted project folder.

```sh
sqlite3 -header -column bookshop.db
```

Try this first query. You should see 56 orders.

```sql
SELECT COUNT(*) AS order_count FROM orders;
```

You can also build a fresh database from the schema and sample data.

```sh
sqlite3 my_bookshop.db < setup.sql
```

Use a new database filename when running `setup.sql`. The project uses fictional data with 16 customers, 17 books, 56 orders, and 103 order lines. The worked answers are in `solutions.sql`. Run an individual answer in your editor or run the full file with `sqlite3 -header -column bookshop.db < solutions.sql`.

## Understand the data

| Table | What each row represents | Key columns |
| --- | --- | --- |
| `customers` | One customer | `customer_id`, `name`, `city` |
| `books` | One book in the catalog | `book_id`, `title`, `category`, `list_price_cents` |
| `orders` | One order placed by a customer | `order_id`, `customer_id`, `order_date`, `status` |
| `order_items` | One book on an order, possibly with several copies | `order_id`, `book_id`, `quantity`, `unit_price_cents` |

Join `customers` to `orders` on `customer_id`, `orders` to `order_items` on `order_id`, and `order_items` to `books` on `book_id`.

Use all orders when counting statuses. For sales, revenue, and purchase activity, use only `completed` orders. Line revenue in US cents is `quantity * unit_price_cents`. Some orders used discounts, so use the recorded sale price from `order_items` for revenue. Dates use `YYYY-MM-DD`, and all four months have completed sales.

## Beginner exercises

| # | Task | Check your result |
| --- | --- | --- |
| 1 | List fiction titles with a list price of $15.00 or less. Return the title and price in cents. Sort by price, then title. | 3 books. |
| 2 | List the order ID and date for each completed order placed in March 2025. Sort by date, then ID. | 13 orders, starting with order 1029. |
| 3 | Count orders in each status across the whole dataset. Sort by status. | 49 completed orders. |
| 4 | Build a receipt for order 1029. Show each book title, quantity, unit price in cents, and line total in cents. Sort by title. | 3 lines that sum to 8,894 cents. |

## Intermediate exercises

| # | Task | Check your result |
| --- | --- | --- |
| 5 | For each month, report the number of completed orders, copies sold, and revenue in cents. Sort chronologically. | March had 13 completed orders and 68,255 cents in revenue. |
| 6 | Find customers with at least two completed orders. Show each customer’s name, completed order count, and total spend in cents. Sort by total spend descending, then customer ID. | 13 customers qualify. |
| 7 | Find customers with zero completed orders, including customers with pending or cancelled orders. Return customer ID and name, sorted by ID. | 3 customers qualify. |
| 8 | Show every catalog title with zero completed copies sold. Include the book ID, title, and copies sold as zero. Sort by book ID. | 2 titles qualify. |
| 9 | Find the top-selling book in each category by completed copies sold. Include every tied winner. Show category, title, and copies sold, sorted by category and title. | 5 rows. The Kids category has two winners. |
| 10 | Extend the monthly revenue query to show the prior month’s revenue and the percentage change, rounded to two decimals. Leave both comparison columns `NULL` for the first month. | February revenue fell by 15.40%. |

If a join gives you more rows than expected, check what each row represents. For exercise 5, an order with three different books appears on three joined rows. For exercises 7 and 8, build a list of completed purchases first or use `NOT EXISTS`. For exercise 9, aggregate by book before ranking within each category. For exercise 10, aggregate by month before using `LAG()`.

## Capstone

Write a short note to the shop owner using your query results. Identify the strongest month by revenue, describe how revenue changed the following month, and name the two tied Kids bestsellers. Include the revenue in dollars, the percentage change, and the number of copies sold for each tied title. A worked example follows the queries in `solutions.sql`.
