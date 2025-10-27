# 🧠 System Architecture

## Backend
- **Framework:** Flask  
- **Database:** SQLite (via SQLAlchemy ORM)  
- **Auth:** Flask-Login & Flask-WTF  
- **Security:** CSRF protection, password hashing, account lockouts

## Core Models
| Model | Purpose |
|--------|----------|
| `User` | User authentication and role management |
| `Game` | Game metadata and performance tracking |
| `PlayRecord` | Individual game play and revenue records |
| `MaintenanceRecord` | Work order tracking and maintenance logs |
| `WorkLog` | Timestamped technician updates |
| `InventoryItem` | Parts and materials tracking |
| `StockHistory` | Historical inventory changes |
| `MaintenanceInventoryUsage` | Records parts used in maintenance |

## Frontend
- **Templating:** Jinja2  
- **Charts:** Chart.js  
- **PDF Reports:** ReportLab  
- **Styling:** Custom CSS for clean, dashboard-like UX