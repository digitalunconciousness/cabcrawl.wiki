# Reports & Analytics

## Executive Summary Dashboard

The Reports page now features a comprehensive Executive Summary showing key metrics at a glance:

### Revenue Summary
- **Total Revenue**: 30-day revenue total prominently displayed
- **Top 5 Games**: Best performing games with daily revenue averages
- **Bottom 3 Games**: Lowest performing games requiring attention
- Direct links to game detail pages for quick action

### Inventory Status
- **Low Stock Items**: Count and list of items below minimum stock levels
- **Pending Requests**: Number and details of pending/approved inventory requests
- Color-coded indicators for stock levels
- Shows current vs. minimum quantities for each item

### Maintenance Status  
- **Open Orders**: Count of active maintenance work orders
- **Active Work List**: Up to 10 most recent open/in-progress orders
- Priority indicators for each order
- Status badges (Open, In Progress)
- Links to detailed maintenance views

## Monthly Performance Tracking

### Automatic Rankings
- **Top 5/Top 10 Counters**: Games automatically ranked monthly
- **Update Schedule**: Runs on the 1st of each month (or first app access after)
- **Ranking Criteria**: Based on previous calendar month's total revenue
- **Historical Data**: Times in Top 5 and Times in Top 10 tracked over time
- **Smart Logic**: Updates at most once per month to prevent double-counting

### How It Works
1. System checks if rankings updated for current month
2. If not, calculates previous month's revenue per game
3. Ranks Floor games with Working counters only
4. Increments Top 5/Top 10 counters for qualifying games
5. Records update date to prevent re-running

## Game Performance
- View total plays, revenue, and averages per game
- Identify **top and bottom performers**
- Export detailed **CSV summaries**
- Track historical Top 5/Top 10 appearances on game detail pages

## Maintenance Reports
- View maintenance summaries by date range (7, 30, 90 days)
- Generate **PDF reports** with timestamped work logs
- Track cost distribution by game or technician

## Visual Analytics
- **Daily Revenue Charts**: 30-day trend lines with Chart.js
- **Game Revenue Comparison**: Bar charts for top performers
- **Performance Indicators**: Color-coded metrics for quick assessment
- **Responsive Design**: Charts adapt to screen size
