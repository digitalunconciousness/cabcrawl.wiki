# 🛠️ Maintenance Workflow

## Creating Work Orders

### Game-Specific Maintenance
1. Navigate to a game's detail page
2. Click "Create Maintenance Order"
3. Fill in issue description and details
4. Optionally add inventory items to use

### General Maintenance (Facility/Equipment)
1. Navigate to **Maintenance → ➕ Create General Work Order**
2. Select work order type:
   - **Facility**: HVAC, electrical, plumbing, structural
   - **Equipment**: Coin changers, POS systems, tools
   - **General**: Inspections, painting, signage, upkeep
3. Specify location/area
4. Describe the issue and initial assessment
5. Set priority and assign technician (optional)

## Operator Workflow
1. Create or open an existing work order
2. Click "Update Work Order" to log work sessions
3. For each work session, document:
   - Work description (what was done)
   - Time spent (hours)
   - Parts used (free-text)
   - Cost for this session
4. **Smart Inventory Management**:
   - Click "➕ Add Inventory Item" to add parts
   - Select item from dropdown (shows available stock)
   - Enter quantity needed
   - Choose action:
     - **✅ Use Now**: Immediately deducts from inventory stock
     - **📋 Request**: Creates inventory request (for out-of-stock items)
   - System auto-suggests action based on availability
   - Add up to 10 items per update
5. Upload maintenance photos
6. Submit — creates timestamped `WorkLog` entry

## Inventory Integration

### Using Inventory Items
- When you select "Use Now", the system:
  - Deducts quantity from available stock
  - Records usage in work order history
  - Adds cost to work order total
  - Creates stock history audit trail
  - Triggers low stock alerts if needed

### Requesting Inventory Items
- When you select "Request", the system:
  - Creates an inventory request linked to work order
  - Sets urgency level (Low/Normal/High/Urgent)
  - Does NOT deduct from inventory
  - Notifies managers of pending request
  - Allows requesting more than available stock

### Visual Indicators
- **Green**: Good stock (>5 items)
- **Orange**: Low stock (≤5 items)
- **Pink "Out"**: No stock available
- Real-time cost calculation as you add items
- Summary shows items to use vs. items to request

## Manager Workflow
1. Review all open and closed maintenance orders
2. Use tab filters:
   - **🚨 Open Orders**: Active work in progress
   - **✅ Closed Orders**: Completed work
   - **📋 All Orders**: Complete history
3. View complete chronological work histories
4. See detailed inventory usage table with:
   - Items used per work order
   - Quantities and costs
   - Date/time of usage
5. Update order status or assign technicians
6. Approve or fulfill inventory requests
7. Export detailed reports with cost breakdowns

## Work Order View
When viewing a work order, you'll see:
- Original issue description
- Complete work log timeline with all updates
- **📦 Inventory Items Used** section (if applicable):
  - Detailed table of all parts used
  - Quantities, unit prices, total costs
  - Timestamp of when each item was used
  - Total inventory cost summary
- Photos and documentation
- Assignment and cost information
