# Sample Data - Finum

This folder contains sample CSV files so you can quickly test the import features.

## Available Files

### 1. example-budgets.csv

**Contents**: 10 budgets (8 monthly + 2 goals)

**Total allocated**: €2,800 monthly + €5,000 goals

**Categories**:
- Alimentation: €500
- Loyer: €1,200
- Transport: €150
- Loisirs: €200
- Épargne: €300
- Santé: €100
- Shopping: €150
- Restaurants: €200
- Vacances: €2,000 (goal)
- Réserve Urgence: €3,000 (goal)

### 2. example-transactions.csv

**Contents**: 19 transactions from January 2026

**Total spent**: ~€2,200

**Recurring transactions**:
- Carrefour (5x) - Grocery shopping
- Rent, Netflix, Spotify - Monthly subscriptions

**Categories represented**:
- Alimentation, Transport, Loisirs, Logement, Restaurants, Santé, Shopping

### 3. example-transactions-multi-currency.csv

**Contents**: 9 transactions in foreign currencies

**Currencies**: USD, GBP, CHF, CAD, JPY

**Purpose**: Test automatic conversion to EUR

## How to Use

### Method 1: Via the Web Interface

1. **Import the budgets**
   ```
   http://localhost:3000/budget
   → Click "Importer CSV" (Import CSV)
   → Select "example-budgets.csv"
   → Import
   ```

2. **Import the transactions**
   ```
   http://localhost:3000/transactions
   → Click "Importer CSV" (Import CSV)
   → Select "example-transactions.csv"
   → Import
   ```

3. **View the dashboard**
   ```
   http://localhost:3000/cockpit
   → All metrics display automatically
   ```

### Method 2: Via API (curl)

```bash
# Import budgets
curl -X POST http://localhost:3000/api/budget/import \
  -H "Cookie: next-auth.session-token=YOUR_TOKEN" \
  -F "file=@sample-data/example-budgets.csv"

# Import transactions
curl -X POST http://localhost:3000/api/transactions/import \
  -H "Cookie: next-auth.session-token=YOUR_TOKEN" \
  -F "file=@sample-data/example-transactions.csv"
```

**Note**: Replace `YOUR_TOKEN` with your session token (see DevTools → Application → Cookies)

## Deduplication Test

To test deduplication:

1. Import `example-transactions.csv` once
2. Re-import the same file
3. Check the message: "0 transaction(s) créée(s), 19 doublons ignorés" (0 transaction(s) created, 19 duplicates skipped)

## Currency Conversion Test

1. Import `example-transactions.csv` (EUR)
2. Import `example-transactions-multi-currency.csv` (multi-currency)
3. Go to `/cockpit`
4. Check that all stats are in EUR (automatic conversion)
5. Go to `/transactions`
6. See the original amounts with their currency in the table

## Expected Metrics (after full import)

After importing `example-budgets.csv` + `example-transactions.csv`:

### Budget
- Total Budgets: 10
- Total Allocated: €7,800
- Total Spent: ~€2,200

### Cockpit
- Daily run-rate: ~€79/day (2200 ÷ 28)
- EOM projection: ~€2,450
- Monthly budget: €2,800
- % used: ~79%
- Top category: Logement (€1,200)

### Transactions
- Total: 19 transactions
- Total amount: ~€2,200
- Average amount: ~€116
- Largest: €1,200 (rent)

## Create Your Own CSVs

### Budget Format

```csv
name,amount,currency,period,category
Mon Budget,500,EUR,monthly,Ma Catégorie
```

**Columns**:
- `name` (required): Budget name
- `amount` (required): Numeric amount
- `currency` (optional, default EUR): EUR, USD, GBP, CHF, CAD, JPY
- `period` (optional, default monthly): monthly, annual, goal
- `category` (optional): Free text

### Transaction Format

```csv
date,amount,merchant,currency,description,category
2026-01-15,45.50,Carrefour,EUR,Courses,Alimentation
```

**Columns**:
- `date` (required): YYYY-MM-DD, DD/MM/YYYY, or DD-MM-YYYY
- `amount` (required): Numeric amount (always positive)
- `merchant` (required): Merchant name
- `currency` (optional, default EUR): Currency
- `description` (optional): Description
- `category` (optional): Category

**Notes**:
- Amounts are always positive (expenses only)
- Duplicate detection uses: date + amount + merchant
- Merchant normalization helps detect patterns (e.g. "Carrefour Paris 15" → "carrefour")

## Accepted Date Formats

```csv
2026-01-15      # ISO (recommended)
15/01/2026      # French format
15-01-2026      # Alternative French format
```

## Amount Cleanup

These formats are accepted and cleaned up automatically:

```csv
45.50           # Standard
45,50           # Decimal comma (FR)
1 234,56        # With spaces
1.234,56        # With dot separators
€45.50          # With currency symbol
-45.50          # Negative (converted to positive)
```

## Troubleshooting

### "Invalid date format"
- Check the date format (YYYY-MM-DD recommended)
- Future dates are not accepted

### "Invalid amount"
- Check that the amount column contains a number
- No text in amount

### "Merchant is required"
- Every row must have a merchant
- No empty rows

### Parsing errors
- Open the CSV in a text editor
- Check the encoding (UTF-8 recommended)
- Check for commas inside fields (use quotes if needed)

---

**Ready for testing!** 🚀
