# 🌟 Features

## 🎮 Game Management
- Track detailed arcade game metadata (manufacturer, year, genre, status)
- Manage **locations** (Floor, Warehouse, Shipped)
- Automatic **revenue tracking** from coin counts
- Upload and view **cabinet photos**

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

## 📊 Reporting
- Generate **PDF and CSV reports**
- Analyze top and bottom performers
- Time-based performance dashboards with **Chart.js**

## 👥 User Roles
| Role | Permissions |
|------|--------------|
| **Read Only** | View games, stats, and reports |
| **Operator** | Add maintenance entries and view logs |
| **Manager** | Add/edit games, manage maintenance, export reports |
| **Admin** | Full control, including user and backup management |