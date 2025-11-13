# Skeeball Integration

Arcade Tracker includes a complete Raspberry Pi-based skeeball scoring system with automatic scoring, real-time revenue tracking, and scalable multi-lane architecture. This integration transforms manual skeeball operations into a fully automated, data-driven system.

## Overview

The skeeball integration provides:
- **Automatic Score Tracking**: GPIO sensors detect balls and calculate scores in real-time
- **Revenue Automation**: Coin counting and daily revenue reconciliation without manual counting
- **Multi-Lane Scalability**: Support for unlimited lanes using Raspberry Pi Pico architecture
- **Hardware Testing Tools**: Built-in GPIO diagnostics and sensor verification
- **Development Simulator**: Full gameplay testing without physical hardware
- **RESTful API**: Programmatic control and monitoring for custom integrations
- **Database Integration**: Seamless sync with Arcade Tracker's revenue and analytics systems

## Features

### Automatic Scoring
- **7-Sensor Configuration**: Complete scoring and coin detection
  - **Coin Input**: Single sensor for coin acceptor or start button
  - **Ball Counter**: Detects balls entering play area
  - **Score 10 Points**: 5 sensors (one per 10-point hole)
  - **Score 50 Points**: 2 sensors (50-point holes)
  - **Lane Track**: 1 sensor for ball roll-down (50 points)
- **Infrared Break-Beam Sensors**: Reliable, accurate detection
- **Configurable Debounce**: Prevents double-counting from sensor bounce (default 0.1s)
- **Real-time Updates**: Instant score display and feedback
- **Point Value Mapping**: Configurable point values per sensor type

### Game Management
- **9-Ball Games**: Standard skeeball game format (configurable)
- **Bonus Games**: Automatic bonus game awards at configurable score thresholds
- **Ball Timeout**: Configurable timeout between balls (prevents stuck games)
- **Coin Integration**: Start games via coin acceptor or manual trigger
- **Persistent State**: Game state survives power loss and system restarts
- **Game State Tracking**: Current ball, total score, bonus status, coin count
- **Session Recording**: Complete game history with timestamps and final scores

### Revenue Tracking & Reconciliation
- **Automatic Coin Counting**: Each coin insertion logged with timestamp
- **Per-Game Revenue**: Revenue tracked for each completed game
- **Daily Reconciliation**: Automated sync to Arcade Tracker database at midnight
- **Revenue Scheduler**: Background process handles daily database updates
- **Play Records Integration**: Revenue stored in standard play_records table
- **Multi-Lane Aggregation**: Revenue tracked independently per lane
- **Historical Data**: Full revenue history with date-based analytics
- **Export Support**: Revenue data included in CSV exports and PDF reports

### Real-Time State Synchronization
- **Live Game State**: Control panel displays current score, balls remaining, and active game status
- **File-Based Architecture**: Raspberry Pi writes game state to JSON file, avoiding GPIO conflicts
- **Stats API Server**: Flask API server on Pi (port 5002) serves real-time data
- **State Sync Process**: Background watcher (`state_sync.py`) syncs state files every second
- **Fast Polling**: Web UI polls API every 0.5-1 seconds for near-instant updates
- **Instant Updates**: `save_state()` called on coin insert, switch trigger, and ball completion

**Update Triggers:**
- 🪙 **Coin Inserted**: New game starts, state saved immediately
- 🎯 **Switch Triggered**: Score updates as ball hits 10pt or 50pt holes  
- ⚾ **Ball Completed**: Final ball score added, balls remaining decremented
- 🏁 **Game Ends**: Final score and game history recorded

**Data Flow:**
```
Hardware (GPIO) → skeeball_main.py → skeeball_state.json (on every event)
  → state_sync.py (watches file) → realtime_state.json (syncs every 1s)
  → stats_api_server.py (HTTP API port 5002) → Flask app (polls every 0.5s)
  → Web UI Control Panel (updates every 500ms)
```

### Multi-Lane Architecture
- **Single Lane Mode**: Pi 4 connected directly to one machine
- **Multi-Lane Mode**: Scalable to unlimited machines
  - Pi 4 acts as coordinator
  - One Pi Pico per lane
  - USB serial communication
  - Independent lane operation

### Web Interface
- **Main Hub** (`/skeeball/`): Overview and lane selection
- **Control Panel** (`/skeeball/control`): Real-time game monitoring
  - Updates every 0.5 seconds for instant feedback
  - Live score tracking during active gameplay
  - Ball counter showing remaining balls
  - Game status (playing/ready/offline)
  - Last event timestamp
- **Simulator** (`/skeeball/simulator`): Test without hardware
- **Statistics** (`/skeeball/stats`): Live revenue analytics
  - Updates every 1 second
  - Total coins inserted (cumulative)
  - Total games played
  - Real-time revenue tracking
- **GPIO Testing** (`/skeeball/gpio-test`): Hardware diagnostics

## Hardware Requirements

### Minimum Setup (Single Lane)
- **Raspberry Pi**: Any model with GPIO (Pi 4 recommended for best performance)
- **MicroSD Card**: 16GB+ recommended (8GB minimum)
- **Power Supply**: Appropriate for Pi model
  - Pi 4: 5V 3A USB-C recommended
  - Pi 3: 5V 2.5A micro-USB
- **Coin Acceptor**: Standard arcade coin mechanism OR simple pushbutton
- **Ball Counter Sensor**: Infrared break-beam sensor for ball detection
- **Scoring Sensors**: 7 infrared break-beam sensors
  - 5 for 10-point holes
  - 2 for 50-point holes  
  - 1 for lane track (roll-down)
- **Wiring**: Breadboard, jumper wires, pull-up resistors (if not built into sensors)

### Optional Components
- **TM1637 Display**: 4-digit 7-segment display for on-machine score display
- **Raspberry Pi Pico**: For multi-lane setups (one per additional lane)
- **USB Cables**: For Pi Pico ↔ Pi 4 communication
- **Relay Modules**: For solenoid control (ball release) and LED power management
- **Enclosure**: Weather-resistant case for electronics protection

## Installation

### 1. Hardware Setup

**Default GPIO Pin Assignments (BCM Numbering):**

```python
# Input Pins (Sensors)
Coin Input:       GPIO 2   # Coin acceptor or start button
Ball Counter:     GPIO 3   # Ball entering play area
Score 10 (5x):    GPIO 4, 5, 6, 7, 8  # Five 10-point holes
Score 50 (2x):    GPIO 9, 10          # Two 50-point holes  
Lane Track:       GPIO 11             # Roll-down (50 points)

# Output Pins (Control)
Solenoid Relay:   GPIO 10  # Ball release mechanism
LED Power Relay:  GPIO 26  # Display/LED power control
```

**Configuration File**: All pin assignments are defined in `config.py` and can be customized for your hardware setup.

**Sensor Wiring:**
- VCC → 3.3V or 5V (check sensor specs)
- GND → Ground
- Signal → GPIO pin (with pull-up resistor)

### 2. Software Configuration

The skeeball system is integrated into Arcade Tracker. Configuration is done via the web interface:

1. Navigate to `/skeeball/control`
2. Configure GPIO pins for your setup
3. Set game parameters (balls per game, bonus threshold)
4. Test sensors using `/skeeball/gpio-test`

### 3. Testing

**Without Hardware (Simulator):**
1. Go to `/skeeball/simulator`
2. Click buttons to simulate coin insertion and scoring
3. Verify game logic and data recording

**With Hardware (GPIO Test):**
1. Go to `/skeeball/gpio-test`
2. Monitor real-time GPIO pin states
3. Trigger each sensor to verify connections
4. Check for proper debouncing

## Usage

### Starting a Game
1. Insert coin or press start button
2. System displays "READY" and ball count
3. Score balls within timeout period
4. Game ends after 9 balls or timeout
5. Bonus game awarded if threshold reached

### Control Panel Operations
- **Start Lane**: Begin accepting coins
- **Stop Lane**: Pause lane operations
- **Reset Lane**: Clear current game state
- **View Status**: Check lane health and statistics
- **Test Mode**: Trigger test events

### Monitoring Statistics
- **Revenue Tracking**: Total coins and revenue per lane
- **Game Count**: Number of games played
- **Average Score**: Performance analytics
- **Uptime**: Lane availability metrics
- **Error Logs**: Hardware and software issues

## API Endpoints

All endpoints require authentication.

### Lane Management
- `GET /skeeball/api/lanes` - List all configured lanes
- `GET /skeeball/api/lanes/<id>/status` - Get lane status
- `GET /skeeball/api/lanes/<id>/stats` - Get lane statistics
- `POST /skeeball/api/lanes/<id>/trigger` - Trigger sensor event
- `POST /skeeball/api/lanes/<id>/reset` - Reset lane state

### Simulator API
- `POST /skeeball/api/simulator/insert-coin` - Insert coin
- `POST /skeeball/api/simulator/score-10` - Trigger 10pt sensor
- `POST /skeeball/api/simulator/score-50` - Trigger 50pt sensor
- `POST /skeeball/api/simulator/lane-track` - Ball in lane
- `POST /skeeball/api/simulator/ball-scored` - Count ball

### Health Check
- `GET /skeeball/api/health` - Check all lanes health status

## Troubleshooting

### Sensors Not Responding
1. Check power supply to sensors (3.3V or 5V)
2. Verify GPIO pin assignments in config
3. Use `/skeeball/gpio-test` to monitor pin states
4. Check for loose wiring or poor connections
5. Verify sensor alignment with ball path

### Double Scoring
1. Increase debounce time in configuration
2. Check sensor positioning (may be too sensitive)
3. Verify sensor type (should be break-beam, not reflective)
4. Inspect for vibration causing false triggers

### Games Not Starting
1. Verify coin sensor connection and configuration
2. Check that lane is in "started" state
3. Review error logs in control panel
4. Test coin sensor in GPIO test page

### Sync Issues
1. Verify network connectivity from Pi to server
2. Check authentication credentials
3. Review server logs for sync errors
4. Confirm game_id exists in database

## Multi-Lane Setup

### Architecture
- One Raspberry Pi 4 runs Arcade Tracker
- Each skeeball lane gets a Pi Pico
- Pi Picos connect to Pi 4 via USB
- Serial bridge handles communication
- Each lane operates independently

### Setup Steps
1. Flash Pi Pico with skeeball firmware
2. Connect sensors to Pi Pico GPIO pins
3. Connect Pi Pico to Pi 4 via USB
4. Configure serial port in Arcade Tracker
5. Register lane in control panel
6. Test connectivity and sensor operation

### Benefits
- Unlimited scalability
- Isolated lane failures
- Easier troubleshooting
- Lower Pi 4 GPIO requirements
- Simpler wiring per machine

## Advanced Configuration

### Game Parameters
- **Balls per Game**: Default 9, configurable
- **Ball Timeout**: Seconds before auto-advance
- **Bonus Threshold**: Score needed for bonus game
- **Coin Value**: For revenue tracking

### Hardware Settings
- **Debounce Time**: Milliseconds to ignore repeat triggers
- **Pull-up/Pull-down**: Sensor signal logic
- **Mock GPIO**: Enable for development on non-Pi systems

### Display Options
- **TM1637 Display**: On-machine score display
- **Console Output**: For debugging
- **Web Display**: Real-time score in browser

## Development

### Mock GPIO Mode
For development on non-Raspberry Pi systems:
```python
from gpiozero.pins.mock import MockFactory
from gpiozero import Device
Device.pin_factory = MockFactory()
```

This enables full testing of game logic without GPIO hardware.

### Testing Workflow
1. Use simulator to test game logic
2. Use mock GPIO for integration testing
3. Use GPIO test page with real hardware
4. Run full games to verify end-to-end

## Support Documentation

For more detailed information:
- `rpi_skeeball/README.md` - Raspberry Pi setup
- `DEPLOYMENT_CHECKLIST.md` - Production deployment
- `MULTI_LANE_ARCHITECTURE.md` - Multi-lane design
- `SKEEBALL_TROUBLESHOOTING.md` - Common issues
- `GPIO_TESTING_README.md` - Hardware testing guide

## Security

All skeeball features are protected by:
- Flask-Login authentication
- CSRF protection on all forms
- Role-based access control
- Same security model as main Arcade Tracker
