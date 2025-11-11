# Skeeball Integration

Arcade Tracker includes a complete Raspberry Pi-based skeeball scoring system with automatic scoring, real-time data sync, and multi-lane support.

## Overview

The skeeball integration allows you to:
- Automatically track scores from physical skeeball machines
- Sync game data in real-time to Arcade Tracker
- Manage multiple skeeball lanes from a single interface
- Test and debug hardware with built-in tools
- Simulate gameplay without physical hardware

## Features

### Automatic Scoring
- **6-Hole Detection**: 10, 20, 30, 40, 50, and 100 point sensors
- **Infrared Sensors**: Break-beam detection for accurate scoring
- **Debounce Logic**: Prevents double-counting from sensor bounce
- **Real-time Updates**: Instant score display and tracking

### Game Management
- **9-Ball Games**: Standard skeeball game format
- **Bonus Games**: Automatic bonus game awards at threshold scores
- **Ball Timeout**: Configurable timeout between balls
- **Coin Integration**: Start games via coin acceptor
- **Persistent State**: Game state survives power loss

### Multi-Lane Architecture
- **Single Lane Mode**: Pi 4 connected directly to one machine
- **Multi-Lane Mode**: Scalable to unlimited machines
  - Pi 4 acts as coordinator
  - One Pi Pico per lane
  - USB serial communication
  - Independent lane operation

### Web Interface
- **Main Hub** (`/skeeball/`): Overview and lane selection
- **Control Panel** (`/skeeball/control`): Start/stop games, view status
- **Simulator** (`/skeeball/simulator`): Test without hardware
- **Statistics** (`/skeeball/stats`): Revenue and play analytics
- **GPIO Testing** (`/skeeball/gpio-test`): Hardware diagnostics

## Hardware Requirements

### Minimum Setup
- Raspberry Pi (any model with GPIO)
- MicroSD card (8GB+)
- Power supply (appropriate for your Pi model)
- Coin acceptor or coin switch
- 6x infrared break-beam sensors (one per score hole)
- Breadboard and jumper wires
- Pull-up resistors (if not built into sensors)

### Optional Components
- TM1637 4-digit 7-segment display (on-machine score display)
- Pi Pico boards (for multi-lane setups)
- USB cables (for Pi Pico communication)

## Installation

### 1. Hardware Setup

**Default GPIO Pin Assignments:**
```
Coin Sensor:   GPIO 17
10pt Hole:     GPIO 22
20pt Hole:     GPIO 23
30pt Hole:     GPIO 24
40pt Hole:     GPIO 25
50pt Hole:     GPIO 27
100pt Hole:    GPIO 18
```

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
