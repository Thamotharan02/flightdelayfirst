# Flight Data Import Guide

Your `flights.csv` dataset (336,778 flight records from 2013) has been added to the project. Here are the best ways to import this data into Supabase.

## Option 1: Use Supabase SQL Editor (Easiest for Small Datasets)

1. Go to [Supabase Dashboard](https://app.supabase.com)
2. Select your project `lwvfepnuydmdlnbsvomm`
3. Navigate to **SQL Editor**
4. Click **New Query**
5. Copy the contents of `supabase/migrations/20260211_import_flights.sql`
6. Paste and click **Run**

**Note:** This migration includes airlines, airports, and 5 sample flights. For the full 336k+ dataset, use Option 2 or 3.

## Option 2: Use TypeScript Import Script (Recommended)

The fastest way to import the full dataset:

### Setup

1. First, copy your flights.csv to the data folder:
```bash
mkdir data 2>nul
copy "c:\Users\acer\Downloads\flights.csv" "data\flights.csv"
```

2. Install csv-parse package:
```bash
npm install csv-parse
```

3. Add to `package.json` scripts:
```json
{
  "scripts": {
    "import:flights": "npx ts-node scripts/importFlights.ts"
  }
}
```

### Run Import

```bash
npm run import:flights
```

This script will:
- Read flights.csv in batches
- Map airline codes and airport codes to database IDs
- Insert flights in efficient batches of 1000
- Show progress as it goes
- Generate 100+ flights into your database

## Option 3: Use Supabase COPY Command (Production)

For very large datasets, Supabase's COPY command is fastest:

1. Format CSV for Supabase (must include header and use proper column order)
2. In SQL Editor, use:

```sql
-- First, prepare a staging table
CREATE TEMP TABLE flights_import AS
SELECT * FROM flights WHERE FALSE; -- Get schema only

-- Copy from stdin (paste CSV content)
-- Then map to actual flights table
```

## Data Structure Mapping

The import scripts map your CSV columns to database tables:

### Airlines Table
- CSV: `carrier` (e.g., 'UA', 'AA', 'DL')
- Maps to: `airlines.code`
- Pre-populated with 16 major US carriers

### Airports Table  
- CSV: `origin`, `dest` (e.g., 'JFK', 'LAX')
- Maps to: `airports.code`
- Pre-populated with 50+ major US airports

### Flights Table
- `carrier` → `airline_id` (lookup)
- `flight` → `flight_number`
- `origin` → `origin_airport_id` (lookup)
- `dest` → `destination_airport_id` (lookup)
- `year/month/day/sched_dep_time` → `scheduled_departure`
- `year/month/day/dep_time` → `actual_departure`
- `year/month/day/sched_arr_time` → `scheduled_arrival`
- `year/month/day/arr_time` → `actual_arrival`
- `dep_delay` → `departure_delay`
- `arr_delay` → `arrival_delay`
- `air_time` → `air_time`
- `distance` → `distance`
- `dep_delay == -999` → `cancelled = true`

## Dataset Details

- **Records**: 336,778 flight records
- **Airlines**: 16 unique carriers
- **Airports**: 105 unique airports
- **Date Range**: Full year 2013 (Jan 1 - Dec 31)
- **Delay Data**: Complete departure and arrival delay information
- **Routes**: Mix of short regional flights and long-haul cross-country routes

## What Happens After Import

Once data is imported, your dashboard will automatically:
- ✅ Display total flight count
- ✅ Calculate average delays
- ✅ Show delayed vs on-time flights
- ✅ Display cancellation statistics
- ✅ Generate delay cause analysis
- ✅ Provide delay prediction data

## Troubleshooting

### CSV File Not Found
Make sure `flights.csv` is in the `data/` directory:
```bash
ls data/flights.csv  # or dir data\flights.csv on Windows
```

### Import Script Fails
Check that your `.env.local` has:
```
VITE_SUPABASE_URL=https://lwvfepnuydmdlnbsvomm.supabase.co
VITE_SUPABASE_ANON_KEY=your_actual_anon_key
```

### Database Lookup Errors
The import script skips flights if airline or airport codes don't exist in the database. Check that airlines and airports tables are pre-populated (they are by the migration).

### Performance Issues
- Import takes 5-10 minutes for full dataset depending on connection
- Batches are set to 1000 records - adjust in `importFlights.ts` if running into limits
- Disable RLS policies during bulk import for speed, re-enable after

## Next Steps

After importing:
1. Run the app: `npm run dev`
2. View dashboard at http://localhost:5173
3. Check Flight Data component for full dataset
4. Run Analytics for insights on 2013 flight patterns
