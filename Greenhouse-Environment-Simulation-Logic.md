# Greenhouse Environment Simulation Logic

## 📊 Simulation Parameters Overview

| Parameter | Influencing Factors | Effect | Formula/Logic |
|-----------|---------------------|---------|---------------|
| **🌡️ TEMPERATURE** | | | |
| | **Window** | Heat exchange with outside | OPEN: +0.12, HALF: +0.05, CLOSED: 0 |
| | **Fan** | Accelerates heat transfer | ON: +0.07, OFF: 0 |
| | **CO2** | Heating effect | +0.25°C/sec (max +5°C above outside) |
| | **Light** | Solar heating | (light/45000) × 0.005 |
| | **Outside** | Base temperature | 8°C-16°C (sinusoidal daily cycle) |
| **💧 HUMIDITY** | | | |
| | **Pump** | Humidification | ON: +0.35, OFF: -0.08 |
| | **Fan** | Humidity reduction | ON: -0.20 |
| | **Window** | Ventilation | OPEN: -0.30, HALF: -0.15 |
| | **Temperature** | Evaporation | (temp - 20) × 0.02 |
| **💡 LIGHT** | | | |
| | **Window** | Light access | OPEN: fast to outside, CLOSED: to minimum |
| | **Time of Day** | Outside light | Day: 0-45000 lux, Night: 50 lux |
| | **Sun Position** | Sinusoidal curve | Peak at noon |
| **🧪 pH LEVEL** | | | |
| | **Pump** | Neutralization | Moves toward 7.0 (rate 0.05) |
| | **CO2** | Acidification | Moves toward 6.0 (rate 0.04) |

---

## 🔄 System Interactions

### **Window State**
- 📉 **OPEN**: Fast temperature equalization, strong humidity decrease, maximum light
- 📊 **HALF**: Moderate effects on all parameters
- 📈 **CLOSED**: Slow changes, minimum light

### **Fan Operation**
- ❄️ **Cooling** through accelerated heat exchange
- 🌬️ **Humidity reduction** through ventilation

### **Water Pump**
- 💦 **Humidity increase** (evaporation)
- ⚖️ **pH normalization** toward neutral (7.0)

### **CO2 Generator**
- 🔥 **Air heating** effect
- 🍋 **Environment acidification** (pH toward 6.0)

---

## 🕒 Time Cycles

### **Daily Cycle:**
- 🌅 **6:00-18:00** - daytime (light available)
- 🌙 **18:00-6:00** - nighttime (minimum light)
- 🔥 **14:00** - peak outside temperature
- ☀️ **12:00** - peak light intensity

### **Physics Model:**
- 📏 All changes are proportional to difference between current and target values
- ⏱️ Multiplied by time (dtSeconds) for realism
- 🎲 Random noise added for natural behavior

---

## ⚙️ Key Constants

| Category | Constant | Value | Description |
|----------|----------|---------|-------------|
| **Temperature** | `BASE_THERMAL_CONDUCTIVITY` | 0.03 | Base insulation factor |
| | `OPEN_WINDOW_HEAT_TRANSFER` | 0.12 | Heat transfer when window open |
| | `CO2_HEATING_RATE` | 0.25 | Temperature increase from CO2 |
| **Humidity** | `PUMP_HUMIDITY_GAIN` | 0.35 | Humidity increase from pump |
| | `FAN_HUMIDITY_LOSS` | -0.20 | Humidity decrease from fan |
| **Light** | `LIGHT_MIN` | 50 | Minimum light level (night) |
| | `DAYTIME_LIGHT_LUX` | 45000 | Maximum daylight intensity |
| **pH** | `NEUTRAL_PH` | 7.0 | Target pH for pump |
| | `ACIDIC_PH` | 6.0 | Target pH for CO2 |

---

## 🎯 Complete Control Strategies

### **Temperature Control**
| Goal | Action | Effect |
|------|--------|---------|
| **Increase Temperature** | Close window | Reduce heat loss |
| | Turn on CO2 | Add heating |
| | Turn off fan | Reduce cooling |
| **Decrease Temperature** | Open window | Increase heat loss |
| | Turn on fan | Accelerate cooling |
| | Turn off CO2 | Remove heating source |

### **Humidity Control**
| Goal | Action | Effect |
|------|--------|---------|
| **Increase Humidity** | Turn on pump | Add moisture |
| | Close window | Reduce ventilation |
| | Turn off fan | Reduce air circulation |
| **Decrease Humidity** | Turn off pump | Stop adding moisture |
| | Open window | Increase ventilation |
| | Turn on fan | Increase air circulation |

### **Light Control**
| Goal | Action | Effect |
|------|--------|---------|
| **Increase Light** | Open window | Maximum outside light |
| | Wait for daytime | Natural light cycle |
| **Decrease Light** | Close window | Minimum internal light |
| | - | Nighttime occurs naturally |

### **pH Control**
| Goal | Action | Effect |
|------|--------|---------|
| **Increase pH (more basic)** | Turn on pump | Move toward neutral (7.0) |
| | Turn off CO2 | Stop acidification |
| **Decrease pH (more acidic)** | Turn on CO2 | Move toward acidic (6.0) |
| | Turn off pump | Stop neutralization |

### **Advanced Multi-Parameter Strategies**

| Scenario | Optimal Actions | Reasoning |
|----------|----------------|-----------|
| **Hot & Humid** | Open window + Fan on | Maximize ventilation |
| **Cold & Dry** | Close window + Pump on | Retain heat & add moisture |
| **Optimal Growth** | Window half + CO2 on | Balance light & CO2 for photosynthesis |
| **pH Correction** | Pump on + CO2 off/on | Fine-tune based on current pH |

---

## ⚠️ Important Notes

- **Trade-offs**: Most actions affect multiple parameters simultaneously
- **Time delays**: Changes occur gradually, not instantly
- **External factors**: Outside temperature and light follow daily cycles
- **No direct light control**: Light primarily depends on window state and time of day


## 🕒 Real-Time Integration

### **Real-World Time Synchronization**
The simulation now integrates with actual real-time data for enhanced realism

This comprehensive logic creates realistic greenhouse dynamics where optimal control requires understanding all parameter interactions!