# Sample Data Files

This folder contains sample data files for practicing Alteryx skills. All records are made up.

## Available Files

| File | Description | Use Case |
|------|-------------|----------|
| `customers.csv` | Customer master data | Joins, filtering |
| `orders.csv` | Sales order data | Calculations, summarization |
| `products.csv` | Product catalog | Lookups, joins |
| `messy_data.csv` | Intentionally messy data | Data cleaning practice |

## File Details

### customers.csv
10 customer records with:
- CustomerID (primary key)
- Name, contact information
- Location data
- Status (Active/Inactive)

### orders.csv
15 order records with:
- OrderID (primary key)
- CustomerID (foreign key)
- Order details
- Discount and status. The file does not say whether `Discount` is a percentage or a dollar amount. Decide which you will assume, and state it with your results

### products.csv
10 product records with:
- ProductID (primary key)
- Product details
- Pricing and cost (`UnitPrice` also appears in orders.csv, so a join adds a `Right_UnitPrice` column)
- Stock status

### messy_data.csv
Intentionally problematic data for practicing:
- Inconsistent formatting
- Missing values
- Case variations
- Various date formats
- Whitespace issues
- An invalid email address and different phone formats

## Practice Exercises

1. **Join Practice**: Join orders with customers and products
2. **Summarization**: Calculate total sales by customer, state, or category. Decide whether to include orders with status `Cancelled`
3. **Data Cleaning**: Clean up messy_data.csv
4. **Filtering**: Find active customers with orders over $100 (six orders, before discount and leaving out cancelled ones)

For more, with answers to check yourself against, see [Practice Exercises](EXERCISES.md).

## How to Use

1. Download the files
2. Use Input Data tool in Alteryx
3. Add a Select tool to set data types; CSV columns all arrive as text
4. Build workflows using these datasets
5. Practice techniques from the guides
