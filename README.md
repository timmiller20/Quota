# Sales Quota & Revenue Planning Tool

A comprehensive web-based tool for planning and managing sales quotas across accounts, sales representatives, and practice areas.

## Features

### 1. Data Import
- Import account data via CSV file
- Required CSV format: `Account Name, Prior Year Bookings`
- Automatically processes and validates imported data

### 2. Projection Methods
Choose between two projection methods:

**Global Growth Rate:**
- Set a single growth percentage that applies to all accounts
- Projected Bookings = Prior Year Bookings × (1 + Growth Rate %)
- Easy bulk calculation for consistent growth scenarios

**Manual Entry:**
- Individually set projected bookings for each account
- Provides flexibility for custom forecasting
- Ideal for accounts with varying growth expectations

### 3. Account Assignment
- Assign each account to a specific sales representative
- One account can only be assigned to one rep
- Text-based input for rep names
- Real-time updates across all views

### 4. Practice Allocation
- Allocate projected bookings across 10 different practices
- Allocations must be in dollar amounts
- **Validation:** Sum of practice allocations must equal total projected bookings
- Visual indicators show allocation status:
  - ✓ Green checkmark for valid allocations
  - ✗ Red error showing discrepancy amount

### 5. Aggregated Views

#### By Rep View
- Total quota for each sales rep
- Breakdown of revenue by practice area
- List of all accounts assigned to each rep

#### By Account View
- Comprehensive account summary
- Prior year vs. projected bookings
- Complete practice allocation breakdown
- Assigned sales representative

#### By Practice View
- Total projected revenue per practice
- Contributing accounts with allocation amounts
- Contributing sales representatives
- Identifies revenue sources by practice area

### 6. Data Persistence

**Save to JSON:**
- Save complete planning session including:
  - All account data
  - Rep assignments
  - Practice allocations
  - Projection settings
- Download as timestamped JSON file

**Load from JSON:**
- Resume previous planning sessions
- Restore all settings and allocations
- Maintains data integrity

**Export to CSV:**
- Export final quota assignments
- Includes all account details and allocations
- Ready for import into other systems

## Getting Started

### 1. Open the Application
Simply open `index.html` in any modern web browser. No installation or server required.

### 2. Import Your Data

**Option A: Use Sample Data**
1. Click "Import CSV"
2. Select `sample-data.csv` (included)
3. Review the 15 sample accounts loaded

**Option B: Use Your Own Data**
1. Create a CSV file with two columns:
   ```
   Account Name,Prior Year Bookings
   Acme Corp,500000
   Tech Inc,250000
   ```
2. Click "Import CSV" and select your file

### 3. Set Projections
1. Choose projection method:
   - **Global Growth Rate:** Enter a percentage (e.g., 10 for 10% growth)
   - **Manual Entry:** Enter projected bookings for each account individually
2. Review calculated projected bookings

### 4. Assign Sales Reps
1. Navigate to "Accounts & Assignment" tab
2. Enter sales rep name for each account
3. Assignments update automatically across all views

### 5. Allocate to Practices
1. Navigate to "Practice Allocation" tab
2. Enter dollar amounts for each of the 10 practices
3. Ensure total allocation equals projected bookings
4. Look for validation status:
   - ✓ Valid = allocations match projected bookings
   - ✗ Off by $X = adjustment needed

### 6. Review Summaries
Use the three summary views to analyze your quota plan:
- **By Rep:** Understand each rep's total quota and practice mix
- **By Account:** Review complete account details
- **By Practice:** Analyze revenue distribution across practices

### 7. Save & Export
- **Save to JSON:** Preserve your work for later editing
- **Export to CSV:** Generate final quota assignments for distribution

## Tips & Best Practices

### Data Entry
- Enter all values as whole numbers (no currency symbols or commas)
- The system automatically formats currency display
- Use Tab key to quickly navigate between fields

### Validation
- Red highlighting indicates allocation errors
- The status column shows exactly how much adjustment is needed
- Fix all validation errors before exporting final data

### Planning Workflow
1. Import accounts
2. Set projection method and calculate projected bookings
3. Assign all accounts to reps
4. Allocate all accounts across practices
5. Review summary views to identify imbalances
6. Adjust allocations as needed
7. Save to JSON (backup)
8. Export to CSV (final deliverable)

### Data Persistence
- Save your work frequently using "Save to JSON"
- Keep JSON files as backups
- Load previous sessions to make adjustments
- Export to CSV only when planning is finalized

## Technical Details

### Browser Compatibility
- Works in all modern browsers (Chrome, Firefox, Safari, Edge)
- No internet connection required after initial page load
- All processing happens client-side in the browser

### File Formats

**CSV Import Format:**
```csv
Account Name,Prior Year Bookings
Account 1,100000
Account 2,200000
```

**JSON Save Format:**
```json
{
  "accounts": [...],
  "projectionMethod": "global",
  "globalGrowthRate": "10",
  "savedAt": "2025-12-07T..."
}
```

**CSV Export Format:**
```csv
Account Name,Assigned Rep,Prior Year Bookings,Projected Bookings,Practice 1,...,Practice 10,Total Allocation
```

### Practice Areas
The tool supports 10 practices labeled:
- Practice 1
- Practice 2
- ...
- Practice 10

These can represent any practice areas relevant to your business (e.g., Cloud Services, Consulting, Support, etc.).

## Troubleshooting

### CSV Import Issues
- Ensure CSV has at least 2 columns
- Check for proper comma separation
- Remove any header rows beyond the first line
- Verify numbers are formatted without currency symbols

### Allocation Validation Errors
- Check that practice allocations sum to projected bookings
- Look for the exact discrepancy in the status column
- Verify all practice fields have numeric values (use 0 for unused practices)

### Data Not Saving
- Use "Save to JSON" button to download backup
- Check browser's download folder for saved files
- Ensure browser allows file downloads

## Example Workflow

1. **Import:** Load `sample-data.csv` → 15 accounts imported
2. **Project:** Set global growth rate to 15% → All projections calculated
3. **Assign:**
   - Assign 5 accounts to "Rep A"
   - Assign 5 accounts to "Rep B"
   - Assign 5 accounts to "Rep C"
4. **Allocate:** For each account, distribute projected bookings across practices
5. **Review:** Check "By Rep" view to see quota distribution
6. **Export:** Download final CSV for distribution

## Support

For issues or questions:
- Review this README
- Check validation messages in the application
- Verify your CSV format matches the examples
- Ensure all allocations are validated before export

## Version

Current Version: 1.0.0
Last Updated: 2025-12-07
