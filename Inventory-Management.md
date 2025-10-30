# 📦 Inventory Management

The Arcade Tracker includes a comprehensive inventory management system for tracking parts, supplies, and inventory requests.

## Overview

The inventory system helps you:
- Track stock levels of parts and supplies
- Monitor low stock items with automated alerts
- Request new inventory items or restock existing ones
- Link inventory requests to maintenance work orders
- Track the full lifecycle of inventory requests with audit history

## Features

### Stock Tracking
- **Current stock levels** with minimum threshold monitoring
- **Unit pricing** and total inventory value calculations
- **Supplier information** and part numbers
- **Compatible games** - link parts to specific arcade machines
- Automatic **low stock alerts** when items fall below minimum threshold

### Inventory Request System

#### Creating Requests
- Request **existing items** (restock) or **new items** (not yet in inventory)
- Specify **quantity needed** and urgency level (Low, Normal, High, Urgent)
- Add **reason/notes** to explain why the item is needed
- Optional: **Link to maintenance work order** for repair-related requests
- Click "Request Parts" button directly from work order details

#### Request Workflow
Requests follow this status progression:
1. **Pending** ⏳ - Initial request submitted
2. **Approved** ✓ - Manager approved the request
3. **Ordered** 📦 - Item has been ordered from vendor
4. **Received** ✅ - Item received and added to inventory
5. **Rejected** ✗ - Request was declined

#### Request Management (Managers/Admins)
- **Quick status updates** from dropdown in requests table
- **Detailed update modal** for full information:
  - Status changes
  - Vendor/supplier information
  - Tracking numbers
  - Estimated arrival dates
  - Additional notes
- Automatic inventory creation when marking requests as "Received"

#### Shipment Tracking (EasyPost API Integration)
The system supports automatic shipment tracking through the EasyPost API:
- **Manual refresh button** - Click "🔄 Update Tracking" to fetch latest status
- **Real-time carrier data** - Works with USPS, UPS, FedEx, DHL, and 100+ carriers
- **Automatic updates**:
  - Current tracking status (in_transit, out_for_delivery, delivered, etc.)
  - Carrier information
  - Estimated delivery date updates
  - Last update timestamp
- **Complete audit trail** - All tracking updates logged with who/when
- **Optional feature** - Works without API key; gracefully degrades
- **Free tier** - 100 tracking requests per month for testing/small operations

**Setup**: See `TRACKING_SETUP.md` for detailed configuration instructions.

#### Full Audit History
Every inventory request includes a complete audit trail showing:
- When the request was created
- All status changes with old and new values
- Tracking number updates
- Vendor information changes
- Estimated arrival date changes
- Notes updates
- **Who made each change** with timestamps

### User Interface Features

#### Clickable Request Rows
Request rows are clickable throughout the application:
- **Inventory page** - Recent requests section
- **Maintenance detail page** - Requested parts table
- **Inventory requests page** - Both pending and history tables
- Hover effects (purple highlight) for visual feedback
- Click anywhere on the row to view full details

#### Request Detail View
Each request has a dedicated detail page showing:
- Complete request information (item, quantity, status, urgency)
- Shipping and tracking information
- Linked work order (if applicable)
- Reason and manager notes
- **Visual timeline** of all changes with color-coded actions
- Update controls for managers/admins

#### Recent Requests Section
The main inventory page displays:
- **Last 10 recent requests** for quick access
- Status indicators with emoji icons
- Who requested each item and when
- Link to view all requests

### Role-Based Permissions

| Role | Permissions |
|------|-------------|
| **Operator** | Create requests, view own requests, delete own pending requests |
| **Manager** | All operator permissions + approve/update/delete any request |
| **Admin** | Full access to all inventory and request management |

## Using the Inventory System

### For Operators
1. Browse inventory from the **Inventory** tab
2. Click **Request Items** to create a new request
3. Choose existing item or new item
4. Fill in quantity, urgency, and reason
5. Optionally link to a work order
6. Submit request and track status

### For Managers/Admins
1. View pending requests with counts in header
2. Quick approve/order/receive from dropdown
3. Or click request for full detail view
4. Update status, add tracking info, vendor details
5. System auto-creates inventory when marking "Received"
6. View full audit history for accountability

### Requesting Parts from Work Orders
1. Open a maintenance work order detail page
2. Click the **Request Parts** button
3. Form pre-populates with the work order linked
4. Fill in item details
5. Request automatically associated with the work order
6. View linked requests in the work order's "Requested Parts" section

## Best Practices

- Set appropriate **minimum stock levels** to trigger alerts
- Use **urgency levels** to prioritize critical requests
- Link requests to **work orders** for better tracking
- Keep **vendor and tracking info** updated for shipment visibility
- Review **audit history** to understand request lifecycle
- Regularly check the **low stock alerts** page

## Technical Details

### Database Schema
- `inventory_item` - Parts and supplies inventory
- `inventory_request` - Request records
- `inventory_request_history` - Full audit trail for each request
- `low_stock_alert` - Automated low stock notifications
- `stock_history` - Historical stock level changes

### Automatic Behaviors
- Low stock alerts created automatically when stock falls below minimum
- Alerts resolved automatically when restocked
- Inventory created automatically when request marked "Received"
- Stock history recorded for all inventory changes
- Request history logged for every field change
