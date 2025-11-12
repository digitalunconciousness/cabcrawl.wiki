# 🌟 Features

## 🎮 Game Management
- Track detailed arcade game metadata (manufacturer, year, genre, status)
- Manage **locations** (Floor, Warehouse, Shipped)
- Automatic **revenue tracking** from coin counts
- Upload and view **cabinet photos**
- **Skeeball Integration**: Raspberry Pi-based automatic scoring and revenue tracking
  - Real-time sensor-based scoring (7 sensors: coin + ball counter + 5 scoring holes)
  - Automatic revenue reconciliation with daily database sync
  - Multi-lane scalability with Raspberry Pi Pico architecture
  - Web-based control panel, simulator, and statistics dashboard
  - GPIO testing and hardware diagnostics tools
  - RESTful API for programmatic control
  - See [Skeeball Integration](Skeeball-Integration) for complete documentation

## 🧩 Maintenance System
- Create and manage **work orders** for:
  - Game-specific repairs
  - General facility maintenance (HVAC, electrical, plumbing)
  - Equipment maintenance (coin changers, POS systems)
- Assign technicians and track **status** (Open, In Progress, Fixed, Deferred)
- Timestamped **work logs** for detailed repair history
- Upload maintenance photos and attach parts used
- **Smart Inventory Integration**:
  - Dynamic inventory rows (add up to 10 items per update)
  - **Use Now**: Immediately deduct parts from stock
  - **Request**: Create inventory request for out-of-stock items
  - Auto-suggest action based on stock availability
  - Real-time cost calculation and stock indicators
  - Color-coded availability (green/orange/pink)
- View detailed inventory usage history per work order

## 📦 Inventory Management
- Track **parts and supplies** with stock levels
- **Low stock alerts** with automated monitoring
- **Inventory request system** with full audit history:
  - Request new items or restock existing inventory
  - Track request status (Pending → Approved → Ordered → Received)
  - Link requests to maintenance work orders
  - Full history tracking with timestamps and user attribution
  - Vendor and tracking number management
  - **Shipment tracking** via EasyPost API (USPS, UPS, FedEx, 100+ carriers)
  - Automatic status updates with manual refresh button
- **Clickable request rows** throughout the interface for easy access to detailed views
- Recent request visibility on main inventory page

## 📊 Reporting & Analytics
- Generate **PDF and CSV reports**
- Analyze top and bottom performers
- Time-based performance dashboards with **Chart.js**
- **Executive Summary Dashboard**:
  - 30-day revenue totals with Top 5 and Bottom 3 game lists
  - Real-time inventory status (low stock alerts, pending requests)
  - Active maintenance orders with priority indicators
  - Quick-access links to detailed views
- **Monthly Performance Tracking**:
  - Automatic Top 5/Top 10 rankings updated monthly
  - Historical counters track game performance over time
  - Rankings based on previous month's total revenue
  - Smart update logic prevents duplicate counts

## 👥 User Roles
| Role | Permissions |
|------|--------------|
| **Read Only** | View games, stats, and reports |
| **Operator** | Add maintenance entries and view logs |
| **Manager** | Add/edit games, manage maintenance, export reports |
| **Admin** | Full control, including user and backup management |