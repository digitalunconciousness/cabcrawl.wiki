# 🌟 Features

## 🎮 Game Management
- Track detailed arcade game metadata (manufacturer, year, genre, status)
- Manage **locations** (Floor, Warehouse, Shipped)
- Automatic **revenue tracking** from coin counts
- Upload and view **cabinet photos**

## 🧩 Maintenance System
- Create and manage **work orders**
- Assign technicians and track **status** (Open, In Progress, Fixed, Deferred)
- Timestamped **work logs** for detailed repair history
- Upload maintenance photos and attach parts used
- **Request parts** directly from work orders with automatic linking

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