# Assignment 2: answers and explanations

## 1. Top customers
**Question:** Which 10 customers brought the most delivered revenue?

**Answer:** Customer 7 (Hamza Baig, Karachi) leads with 392,261.5 from 42 orders, about 2.3 times the next customer, and 8 of the top 10 are in Karachi.

**How the query works:** Joins customers to orders to items, keeps delivered orders and adds up revenue per customer_id. Grouping by ID keeps the two Hamza Baigs separate. COUNT(DISTINCT) stops an order with several items being counted more than once.

## 2. Revenue by category
**Question:** How much delivered revenue did each category earn?

**Answer:** Grocery earns the most (5,625,515.5), followed by Home (5,114,250); together they make about 60% of delivered revenue.

**How the query works:** Each item row gets its category from products and its status from orders. COALESCE treats a missing discount as zero.

## 3. Months and growth
**Question:** How did delivered revenue change each month?

**Answer:** Revenue peaked in January 2026 (1,882,195) and was lowest in September 2026 (1,148,671), a 30.3% fall from August.

**How the query works:** strftime cuts each date down to year and month. pct_change compares each month with the one before, so the first month is blank.

## 4. Payments
**Question:** What share of paid orders uses each method, and is every unpaid order cancelled or pending?

**Answer:** Of 1,808 paid orders, cash has 40.3%, JazzCash 20.3%, Easypaisa 20.1% and card 19.3%; all 192 unpaid orders are cancelled (184) or pending (8).

**How the query works:** The first query counts paid orders per method. The LEFT JOIN keeps every order, and WHERE ... IS NULL leaves those with no paid payment.

## 5. City and segment
**Question:** Which city and segment earns the most, and which segment earns more per customer?

**Answer:** Karachi Regular earns the most (5,870,938), but Premium earns more per customer (about 64,612 against 58,320), counting customers with at least one delivered order.

**How the query works:** SQL gives one row per customer. The pivot table adds them up by city and segment, and the mean gives revenue per customer.

## 6. The fan-out check
**Question:** Do three ways of totalling delivered revenue agree?

**Answer:** (a) and (b) are both 17,878,056.5, but (c) is 53,634,387.5, about three times too high. (a) and (b) measure the same sales, one stored per order and one built from its items. In (c), the join makes one row per item, so an order's total is added once for every item in it.

**How the query works:** Three small queries placed side by side. Only (c) sums an order-level number after the rows have been multiplied by items.

## Findings
1. Grocery and Home bring about 60% of delivered revenue (Grocery 31.5%, Home 28.6%).
2. Karachi brings about 43% of delivered revenue (7,744,821), and Karachi Regular is the largest city-segment group.
3. Delivered revenue fell 30.3% from August to September 2026, to the lowest month of the year. The data shown here does not explain why.

## Limitations
1. The data covers only one year, so it cannot show whether monthly changes are seasonal.
2. There is no product cost, so revenue says nothing about profit.