# Documentation for Adaptive Cover Sensor Platform

This document provides an overview of the code for the **Adaptive Cover Sensor Platform**, which is part of a Home Assistant integration. The platform includes several sensor entities that provide information about the state, timing, and control method of adaptive covers (e.g., blinds, awnings, or tilt mechanisms).

---

## Table of Contents
1. **Overview**
2. **Code Structure**
   - `async_setup_entry`
   - `AdaptiveCoverSensorEntity`
   - `AdaptiveCoverTimeSensorEntity`
   - `AdaptiveCoverControlSensorEntity`
3. **Configuration and Usage**
4. **Attributes and Properties**
5. **Dependencies**

---

## 1. Overview

The **Adaptive Cover Sensor Platform** is designed to integrate with Home Assistant to provide sensor data for adaptive covers. It includes three types of sensor entities:
- **Cover Position Sensor**: Tracks the position of the cover (e.g., percentage open/closed).
- **Time Sensors**: Track the start and end times for sun-related events (e.g., when the cover should open or close).
- **Control Method Sensor**: Tracks the control method used for the adaptive cover.

The platform uses a `CoordinatorEntity` to manage updates from a `AdaptiveDataUpdateCoordinator`, ensuring that the sensor states are updated dynamically.

---

## 2. Code Structure

### `async_setup_entry`
This function initializes the sensor entities when the integration's configuration entry is set up.

- **Parameters**:
  - `hass`: The Home Assistant instance.
  - `config_entry`: The configuration entry for the integration.
  - `async_add_entities`: A callback to add entities to Home Assistant.

- **Functionality**:
  - Retrieves the `name` and `coordinator` from the configuration entry.
  - Creates instances of the following sensor entities:
    - `AdaptiveCoverSensorEntity`: Tracks the cover position.
    - `AdaptiveCoverTimeSensorEntity`: Tracks start and end times for sun events.
    - `AdaptiveCoverControlSensorEntity`: Tracks the control method.
  - Adds the entities to Home Assistant using `async_add_entities`.

---

### `AdaptiveCoverSensorEntity`
This class represents the sensor entity for tracking the position of the adaptive cover.

- **Attributes**:
  - `_attr_state_class`: Set to `SensorStateClass.MEASUREMENT` to indicate that the sensor provides a measurement.
  - `_attr_native_unit_of_measurement`: Set to `PERCENTAGE` to indicate the unit of measurement.
  - `_attr_icon`: The icon displayed for the sensor in the UI.
  - `_attr_has_entity_name`: Set to `True` to indicate that the entity name is part of the entity ID.
  - `_attr_should_poll`: Set to `False` to disable polling (updates are handled by the coordinator).

- **Methods**:
  - `__init__`: Initializes the sensor entity with a unique ID, Home Assistant instance, configuration entry, name, and coordinator.
  - `_handle_coordinator_update`: Handles updates from the coordinator and updates the sensor state.
  - `name`: Returns the name of the entity.
  - `native_value`: Returns the current state of the sensor (e.g., cover position).
  - `device_info`: Returns device information for the sensor.
  - `extra_state_attributes`: Returns additional state attributes (e.g., cover type).

---

### `AdaptiveCoverTimeSensorEntity`
This class represents the sensor entity for tracking the start and end times of sun-related events.

- **Attributes**:
  - `_attr_device_class`: Set to `SensorDeviceClass.TIMESTAMP` to indicate that the sensor provides a timestamp.
  - `_attr_has_entity_name`: Set to `True` to indicate that the entity name is part of the entity ID.
  - `_attr_should_poll`: Set to `False` to disable polling (updates are handled by the coordinator).

- **Methods**:
  - `__init__`: Initializes the sensor entity with a unique ID, Home Assistant instance, configuration entry, name, sensor name, key, icon, and coordinator.
  - `_handle_coordinator_update`: Handles updates from the coordinator and updates the sensor state.
  - `name`: Returns the name of the entity.
  - `native_value`: Returns the current state of the sensor (e.g., start or end time).
  - `device_info`: Returns device information for the sensor.

---

### `AdaptiveCoverControlSensorEntity`
This class represents the sensor entity for tracking the control method used for the adaptive cover.

- **Attributes**:
  - `_attr_has_entity_name`: Set to `True` to indicate that the entity name is part of the entity ID.
  - `_attr_should_poll`: Set to `False` to disable polling (updates are handled by the coordinator).
  - `_attr_translation_key`: Set to `"control"` for translation purposes.

- **Methods**:
  - `__init__`: Initializes the sensor entity with a unique ID, Home Assistant instance, configuration entry, name, and coordinator.
  - `_handle_coordinator_update`: Handles updates from the coordinator and updates the sensor state.
  - `name`: Returns the name of the entity.
  - `native_value`: Returns the current state of the sensor (e.g., control method).
  - `device_info`: Returns device information for the sensor.

---

## 3. Configuration and Usage

To use this integration, you need to:
1. Add the integration to Home Assistant via the UI or configuration file.
2. Configure the sensor type (e.g., `cover_blind`, `cover_awning`, `cover_tilt`).
3. The integration will automatically create the following sensors:
   - **Cover Position**: Tracks the position of the cover.
   - **Start Sun**: Tracks the start time for sun-related events.
   - **End Sun**: Tracks the end time for sun-related events.
   - **Control Method**: Tracks the control method used for the adaptive cover.

---

## 4. Attributes and Properties

### Common Attributes (All Sensor Entities)
- `_attr_unique_id`: A unique identifier for the sensor.
- `_attr_icon`: The icon displayed in the UI.
- `_attr_has_entity_name`: Indicates that the entity name is part of the entity ID.
- `_attr_should_poll`: Disables polling (updates are handled by the coordinator).

### Sensor-Specific Attributes
- **Cover Position Sensor**:
  - `_attr_state_class`: Set to `MEASUREMENT`.
  - `_attr_native_unit_of_measurement`: Set to `PERCENTAGE`.
- **Time Sensors**:
  - `_attr_device_class`: Set to `TIMESTAMP`.
- **Control Method Sensor**:
  - `_attr_translation_key`: Set to `"control"`.

---

## 5. Dependencies

This integration depends on the following:
- **Home Assistant Core**: The platform is built for Home Assistant and uses its core components.
- **AdaptiveDataUpdateCoordinator**: A custom coordinator that manages data updates for the sensors.
- **Configuration Entry**: The integration requires a valid configuration entry with the necessary parameters (e.g., `name`, `sensor_type`).

---

This documentation provides a comprehensive overview of the **Adaptive Cover Sensor Platform** code. For further details, refer to the Home Assistant developer documentation and the integration's configuration options.