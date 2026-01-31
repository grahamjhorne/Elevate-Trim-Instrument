# Elevator Trim Indicator - Technical Specification

![Status](https://img.shields.io/badge/status-design-blue)
![Version](https://img.shields.io/badge/version-1.0-green)
![Platform](https://img.shields.io/badge/platform-ESP32-red)

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Visual Design](#visual-design)
- [Hardware Specifications](#hardware-specifications)
- [Software Architecture](#software-architecture)
- [Data Protocol](#data-protocol)
- [Implementation Guide](#implementation-guide)
- [Testing Requirements](#testing-requirements)
- [Future Enhancements](#future-enhancements)

---

## Overview

The Elevator Trim Indicator is a visual instrument for flight simulator cockpit displays that shows the current aircraft elevator trim position in real-time. The instrument features a vertical scale with a dynamic pointer that moves to indicate trim state from full nose-down to full nose-up.

### Key Features

- ✈️ Real-time elevator trim visualization
- 📊 Vertical scale with 3D sculptured appearance
- 🎯 High-precision pointer positioning
- 🔌 USB serial connectivity
- ⚡ Low-latency updates (<50ms)
- 🎨 Grayscale OLED display with anti-aliasing

### Application

Designed for X-Plane flight simulator integration with physical cockpit hardware.

---

## System Architecture

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Raspberry Pi                             │
│                                                             │
│  ┌──────────────┐         ┌─────────────────────┐           │
│  │  X-Plane     │  UDP    │  Python Bridge      │           │
│  │  12.3        ├────────►│  Script             │           │
│  │              │         │                     │           │
│  └──────────────┘         └──────────┬──────────┘           │
│                                      │ USB Serial           │
└──────────────────────────────────────┼──────────────────────┘
                                       │
                                       ▼
                          ┌────────────────────────┐
                          │      ESP-32            │
                          │                        │
                          │  ┌──────────────────┐  │
                          │  │  Arduino Sketch  │  │
                          │  │  (C++)           │  │
                          │  └────────┬─────────┘  │
                          │           │            │
                          └───────────┼────────────┘
                                      │
                                      ▼
                          ┌────────────────────────┐
                          │   SSD1322 OLED Display │
                          │   64×256 pixels        │
                          │   Grayscale            │
                          └────────────────────────┘
```

### Data Flow

```mermaid
graph LR
    A[X-Plane 12.3] -->|UDP Data-Ref| B[Python Script]
    B -->|USB Serial| C[ESP-32]
    C -->|Display Commands| D[OLED Screen]
```

### Component Summary

| Component | Purpose | Interface |
|-----------|---------|-----------|
| X-Plane 12.3 | Flight simulator | UDP (Data-Refs) |
| Python Bridge | Data capture & relay | UDP → Serial |
| ESP-32 | Display controller | USB Serial |
| OLED Display | Visual output | SPI (SSD1322) |

---

## Visual Design

### Display Preview

The following interactive demonstration shows the elevator trim indicator at different positions:

**Preview:** [View Interactive Demo](trim_indicator.html)

### Design Positions

| Trim State | Value | Description | Visual |
|------------|-------|-------------|--------|
| Full Nose Down | -1.00 | Maximum nose-down trim | Pointer at top (50% visible) |
| Neutral | 0.00 | Take-off trim position | Pointer centered on "N" |
| Full Nose Up | +1.00 | Maximum nose-up trim | Pointer at bottom (50% visible) |

### Display Dimensions

```
Physical Screen:     64 × 256 pixels
Active Display:      48 × 215 pixels
Margins (centered):  8px left/right, 20-21px top/bottom
```

### Layout Components

#### Static Elements (Rendered Once)

**1. Top Label**
```
Content:     "NOSE DOWN"
Font:        Helvetica Bold 8px
Position:    Center horizontal, Y=5px from top
Effect:      3D embossed (white with shadows)
```

**2. Bottom Label**
```
Content:     "NOSE UP"
Font:        Helvetica Bold 8px
Position:    Center horizontal, Y=5px from bottom
Effect:      3D embossed (white with shadows)
```

**3. Scale Lines**

The scale consists of 13 lines total (left side of display):

```
         ─────────────── Major (18px)        Top: -1.00
         ──────── Minor (12px)
         ─────────────── Major (18px)
         ──────── Minor (12px)
         ─────────────── Major (18px)
         ──────── Minor (12px)
    N    ──────────────────────────── Neutral (28px, 3px wide)  ← Center: 0.00
         ──────── Minor (12px)
         ─────────────── Major (18px)
         ──────── Minor (12px)
         ─────────────── Major (18px)
         ──────── Minor (12px)
         ─────────────── Major (18px)        Bottom: +1.00
```

**Neutral Line (Center):**
- Length: 28px
- Width: 3px (heaviest)
- Label: "N" at X=1px (11px font)
- Effect: Multi-layer 3D with gradient

**Major Lines (6 total):**
- Length: 18px
- Width: 2px
- Color: White with gradient
- Effect: 3D raised appearance

**Minor Lines (6 total):**
- Length: 12px
- Width: 1px
- Color: Light gray (#CCCCCC)
- Effect: Subtle 3D

#### Dynamic Element (Updates with Data)

**Pointer (Triangle)**

```
Dimensions:  22px wide × 19px tall
Shape:       Equilateral triangle
Orientation: Base on right, pointing left
Position:    Right edge, variable Y
```

**3D Rendering Layers:**
1. Deep shadow (black, +1X +2Y offset)
2. Medium shadow (dark gray #222222, +1Y offset)
3. Dark bottom face (gradient #555555 → #666666)
4. Main body (vertical gradient white → gray)
5. Top face highlight (gradient light gray → white)
6. Top edge bright highlight (white, 1.5px, 90% opacity)
7. Bottom edge (dark gray #333333)
8. Outline (medium gray #666666, 0.5px)

### 3D Effect Technique

All elements use multi-layer rendering for sculptured appearance:

```
Layer 1 (Bottom):  Black shadow (+2Y offset)
Layer 2:           Dark gray (+1Y offset)
Layer 3:           Main element with gradient
Layer 4 (Top):     White highlight (-1Y offset, semi-transparent)
```

---

## Hardware Specifications

### Bill of Materials

| Component | Specification | Quantity | Notes |
|-----------|--------------|----------|-------|
| Microcontroller | ESP-32 DevKit | 1 | Any ESP-32 variant |
| Display | OLED 64×256px, SSD1322 | 1 | Grayscale (4-bit, 16 levels) |
| Host Computer | Raspberry Pi 5 | 1 | Running X-Plane 12.3 |
| USB Cable | USB-A to Micro-USB/USB-C | 1 | For ESP-32 connection |

### Display Specifications

```yaml
Driver:          SSD1322
Resolution:      64 (W) × 256 (H) pixels
Color Depth:     4-bit grayscale (16 shades)
Interface:       SPI
Voltage:         3.3V / 5V compatible
Viewing Angle:   160°+
Contrast Ratio:  High (OLED)
```

### ESP-32 Pin Configuration

```cpp
// SSD1322 OLED Connection (typical SPI configuration)
#define OLED_MOSI   23  // Data
#define OLED_CLK    18  // Clock
#define OLED_DC     16  // Data/Command
#define OLED_CS     5   // Chip Select
#define OLED_RESET  17  // Reset
```

### Power Requirements

- ESP-32: ~500mA @ 5V (active)
- OLED Display: ~200mA @ 5V (typical pattern)
- **Total: ~700mA @ 5V** (USB powered)

---

## Software Architecture

### Python Bridge Script (Raspberry Pi)

**Purpose:** Capture X-Plane data-refs via UDP and relay to ESP-32 via USB serial

#### Requirements

```bash
pip install pyserial
```

#### Responsibilities

1. ✅ Subscribe to X-Plane UDP data-refs
2. ✅ Parse elevator trim value (`sim/cockpit2/controls/elevator_trim`)
3. ✅ Format messages for serial transmission
4. ✅ Transmit via USB serial at 115200 baud
5. ✅ Handle connection errors and auto-reconnect
6. ✅ Logging for debugging

#### Pseudocode Structure

```python
import serial
import socket
import struct
import time

# Configuration
XPLANE_IP = "127.0.0.1"
XPLANE_PORT = 49000
SERIAL_PORT = "/dev/ttyUSB0"  # ESP-32 connection
BAUD_RATE = 115200

def setup_xplane_connection():
    """Subscribe to elevator trim data-ref"""
    pass

def parse_trim_value(udp_data):
    """Extract trim value from X-Plane UDP packet"""
    pass

def send_to_esp32(trim_value):
    """Format and send via serial: TRIM:<value>\n"""
    pass

def main():
    while True:
        # Receive UDP from X-Plane
        # Parse trim value
        # Send to ESP-32
        # Handle errors
        pass
```

### Arduino Sketch (ESP-32)

**Purpose:** Receive serial data and render display

#### Requirements

```cpp
// Library installation (Arduino IDE)
// U8g2 by olikraus - for SSD1322 display driver
```

#### Responsibilities

1. ✅ Initialize SSD1322 display
2. ✅ Render static elements once (scale, labels)
3. ✅ Receive and parse serial messages
4. ✅ Calculate pointer position from trim value
5. ✅ Update pointer (partial refresh only)
6. ✅ Handle invalid data gracefully

#### Code Structure

```cpp
#include <U8g2lib.h>

// Display configuration
U8G2_SSD1322_NHD_256X64_F_4W_HW_SPI u8g2(...);

// Positioning parameters (ADJUSTABLE)
#define DISPLAY_OFFSET_X  8     // Horizontal offset
#define DISPLAY_OFFSET_Y  20    // Vertical offset
#define DISPLAY_WIDTH     48    // Active display width
#define DISPLAY_HEIGHT    215   // Active display height

// Global state
float currentTrimValue = 0.0;

void setup() {
    Serial.begin(115200);
    u8g2.begin();
    renderStaticElements();  // Draw once
}

void loop() {
    if (Serial.available()) {
        String message = Serial.readStringUntil('\n');
        float trimValue = parseMessage(message);
        
        if (trimValue != currentTrimValue) {
            updatePointer(trimValue);
            currentTrimValue = trimValue;
        }
    }
}

void renderStaticElements() {
    // Draw scale lines
    // Draw "N" label
    // Draw "NOSE DOWN" / "NOSE UP" labels
}

void updatePointer(float trimValue) {
    // Clear old pointer
    // Calculate new position
    // Draw pointer at new position
}

float parseMessage(String msg) {
    // Parse "TRIM:<value>" format
    // Return float value
}
```

---

## Data Protocol

### X-Plane Data-Ref

```yaml
Data-Ref Name:   sim/cockpit2/controls/elevator_trim
Data Type:       Float
Range:           -1.0 to +1.0
Resolution:      0.01 (2 decimal places)
Update Rate:     20-30 Hz (X-Plane dependent)
```

### USB Serial Protocol

**Connection Parameters:**

```
Baud Rate:       115200
Data Bits:       8
Parity:          None
Stop Bits:       1
Flow Control:    None
```

**Message Format:**

```
TRIM:<value>\n
```

**Examples:**

```
TRIM:-1.00\n    # Full nose down
TRIM:-0.45\n    # Partial nose down
TRIM:0.00\n     # Neutral
TRIM:0.67\n     # Partial nose up
TRIM:1.00\n     # Full nose up
```

**Protocol Rules:**

- ✅ Each message terminated with newline (`\n`)
- ✅ Value format: `[-]D.DD` (sign + digit + decimal + 2 digits)
- ✅ Leading zero required: `0.35` ✓  `.35` ✗
- ✅ Positive values: `0.35` or `+0.35` both valid
- ❌ Invalid messages: ignored, last valid value retained

**Error Handling:**

| Condition | Action |
|-----------|--------|
| Out of range (< -1.0) | Clamp to -1.00 |
| Out of range (> +1.0) | Clamp to +1.00 |
| Malformed message | Log error, ignore |
| No data received (timeout) | Retain last valid value |
| Serial disconnect | Attempt reconnect |

---

## Implementation Guide

### Position Calculation

The pointer position is calculated using the following formula:

```cpp
// Constants
const int CENTER_Y = DISPLAY_OFFSET_Y + (DISPLAY_HEIGHT / 2);
const int POINTER_HEIGHT = 19;
const int HALF_RANGE = CENTER_Y - (POINTER_HEIGHT / 2);

// Calculation
int pointerY = CENTER_Y + (trimValue * HALF_RANGE);
```

**Mapping:**

| Trim Value | Pointer Y Position | Description |
|------------|-------------------|-------------|
| -1.00 | `POINTER_HEIGHT / 2` | Top extreme (50% visible) |
| 0.00 | `CENTER_Y` | Vertical center |
| +1.00 | `DISPLAY_HEIGHT - (POINTER_HEIGHT / 2)` | Bottom extreme (50% visible) |

### Display Positioning

To adjust the instrument position on the physical screen:

```cpp
// Center on 64×256 screen
#define DISPLAY_OFFSET_X  ((64 - 48) / 2)   // = 8
#define DISPLAY_OFFSET_Y  ((256 - 215) / 2) // = 20 or 21

// Custom positioning examples:
// Top-left:
// #define DISPLAY_OFFSET_X  0
// #define DISPLAY_OFFSET_Y  0

// Bottom-right:
// #define DISPLAY_OFFSET_X  (64 - 48)   // = 16
// #define DISPLAY_OFFSET_Y  (256 - 215) // = 41
```

### Optimization Tips

**Static Element Rendering:**
```cpp
// Render once in setup(), never again
void renderStaticElements() {
    u8g2.clearBuffer();
    drawScaleLines();
    drawLabels();
    u8g2.sendBuffer();  // Send to display once
}
```

**Pointer Updates:**
```cpp
// Only update changed region
void updatePointer(float trimValue) {
    // Option 1: Clear entire display and redraw all
    // (Simple but may flicker)
    
    // Option 2: Clear only pointer region
    // (More complex but smoother)
    clearPointerRegion(oldPointerY);
    drawPointer(newPointerY);
    u8g2.sendBuffer();
}
```

### Grayscale Rendering

The SSD1322 supports 16 levels of gray (4-bit):

```cpp
// Grayscale values (0-15)
#define BLACK      0
#define DARK_GRAY  4
#define MED_GRAY   8
#define LIGHT_GRAY 12
#define WHITE      15

// Example: 3D shadow effect
u8g2.setDrawColor(BLACK);      // Bottom shadow
u8g2.drawLine(...);
u8g2.setDrawColor(DARK_GRAY);  // Medium shadow
u8g2.drawLine(...);
u8g2.setDrawColor(WHITE);      // Main element
u8g2.drawLine(...);
```

---

## Testing Requirements

### Unit Testing

**Python Bridge:**
- [ ] X-Plane UDP connection established
- [ ] Correct data-ref subscription
- [ ] Trim value parsing accuracy
- [ ] Serial message formatting
- [ ] Error handling (disconnect/reconnect)

**Arduino Sketch:**
- [ ] Serial message parsing
- [ ] Trim value range validation (-1.00 to +1.00)
- [ ] Pointer position calculation
- [ ] Display initialization
- [ ] Static element rendering

### Integration Testing

- [ ] End-to-end data flow (X-Plane → Display)
- [ ] Latency measurement (<50ms target)
- [ ] Serial communication reliability
- [ ] Display update responsiveness
- [ ] Long-duration stability test (1+ hour)

### Visual Testing

- [ ] 3D appearance of all elements
- [ ] Scale line alignment and spacing
- [ ] Pointer visibility at all positions
- [ ] Text readability
- [ ] No flicker during updates
- [ ] Correct trim value mapping

**Test Cases:**

| Test | Trim Value | Expected Pointer Position | Pass/Fail |
|------|------------|---------------------------|-----------|
| Full Nose Down | -1.00 | Top edge (50% visible) | ⬜ |
| Neutral | 0.00 | Center (on "N") | ⬜ |
| Full Nose Up | +1.00 | Bottom edge (50% visible) | ⬜ |
| Mid Nose Down | -0.50 | Between neutral and top | ⬜ |
| Mid Nose Up | +0.50 | Between neutral and bottom | ⬜ |

---

## Future Enhancements

### Phase 2 Features

- [ ] **Brightness Control:** Auto-adjust based on cockpit lighting data-ref
- [ ] **Numeric Display:** Show exact trim value (e.g., "-0.45") below scale
- [ ] **Trim Rate Indicator:** Show rate of change with arrows
- [ ] **Audio Feedback:** Beep at extreme trim positions
- [ ] **Multi-Aircraft Support:** Different trim ranges per aircraft type

### Phase 3 Features

- [ ] **Color OLED Support:** Green scale for normal, amber for caution zones
- [ ] **Autopilot Integration:** Indicate when autopilot is trimming
- [ ] **Trim Wheel Visualization:** Show physical trim wheel position
- [ ] **Historical Trend:** Mini-graph showing trim changes over time
- [ ] **Customizable Themes:** User-selectable color schemes

### Additional Data-Refs

```yaml
# Potential future integrations:
sim/cockpit2/autopilot/autothrottle_on:     bool
sim/flightmodel/position/indicated_airspeed: float
sim/cockpit2/controls/aileron_trim:         float  # For aileron trim indicator
sim/cockpit2/controls/rudder_trim:          float  # For rudder trim indicator
```

---

## Appendix

### A. Reference Files

- `trim_indicator.html` - Interactive visual demonstration
- `ELEVATOR_TRIM_SPEC.md` - This specification document
- `python_bridge.py` - Python script (to be developed)
- `trim_display.ino` - Arduino sketch (to be developed)

### B. Dependencies

**Python:**
```
pyserial==3.5
```

**Arduino:**
```
U8g2lib (Install via Library Manager)
```

### C. Troubleshooting

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| No display output | Wrong SPI pins | Verify pin configuration |
| Pointer not moving | Serial not connected | Check USB connection |
| Incorrect trim values | Wrong data-ref | Verify X-Plane data-ref name |
| Flickering display | Full refresh mode | Implement partial refresh |
| Serial timeout | Wrong baud rate | Verify both sides use 115200 |

### D. License

This specification is part of a flight simulator cockpit project.

**Status:** Design Phase  
**Version:** 1.0  
**Last Updated:** January 31, 2026

---

## Contributors

- Design & Specification: Graham Horne
- Implementation: TBD
- Testing: TBD

---

**Questions or Issues?** Please open an issue in the repository.

**Want to Contribute?** Pull requests welcome!
