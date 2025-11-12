# 🧠 System Architecture

## Backend
- **Framework:** Flask  
- **Database:** SQLite (via SQLAlchemy ORM)  
- **Auth:** Flask-Login & Flask-WTF  
- **Security:** CSRF protection, password hashing, account lockouts
- **Hardware Integration:** GPIO control via gpiozero (Raspberry Pi skeeball)
- **Serial Communication:** PySerial for multi-lane Pi Pico coordination

## Core Models
| Model | Purpose |
|--------|----------|
| `User` | User authentication and role management |
| `Game` | Game metadata and performance tracking |
| `PlayRecord` | Individual game play and revenue records (includes skeeball) |
| `MaintenanceRecord` | Work order tracking and maintenance logs |
| `WorkLog` | Timestamped technician updates |
| `InventoryItem` | Parts and materials tracking |
| `StockHistory` | Historical inventory changes |
| `MaintenanceInventoryUsage` | Records parts used in maintenance |

## Skeeball Architecture

### Hardware Layer
- **Raspberry Pi 4**: Main coordinator running Arcade Tracker + Flask app
- **GPIO Sensors**: 7 infrared break-beam sensors per lane (coin, ball counter, 5 scoring holes)
- **Raspberry Pi Pico** (optional): Per-lane controllers for multi-lane setups
- **USB Serial Bridge**: Communication between Pi 4 and Pi Picos

### Software Components
| Component | Purpose |
|-----------|----------|
| `config.py` | GPIO pin assignments and game parameters |
| `game_logic.py` | Core game state machine and scoring logic |
| `gpio_init.py` | GPIO initialization and mock GPIO support |
| `lane_controller.py` | Individual lane controller wrapper |
| `lane_manager.py` | Multi-lane coordinator and state management |
| `serial_bridge.py` | Pi Pico serial communication handler |
| `skeeball_routes.py` | Flask routes and RESTful API endpoints |
| `revenue_scheduler.py` | Daily revenue reconciliation background process |

### Revenue Flow
1. **Coin Insertion** → GPIO sensor triggers lane controller
2. **Game Play** → Scores tracked in real-time, revenue logged
3. **Game Complete** → Final score and revenue stored in lane controller
4. **Daily Sync** → Revenue scheduler (midnight) syncs to `play_records` table
5. **Analytics** → Revenue included in all Arcade Tracker reports and dashboards

## Frontend
- **Templating:** Jinja2  
- **Charts:** Chart.js  
- **PDF Reports:** ReportLab  
- **Styling:** Custom CSS for clean, dashboard-like UX