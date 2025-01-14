### Documentation for the Adaptive Cover Switch Platform

This document provides an overview of the code for the Adaptive Cover Switch platform, which is part of the Adaptive Cover integration in Home Assistant. The code defines a custom switch entity that can be used to control various aspects of adaptive covers, such as manual override, climate mode, and sensor toggles.

---

### Table of Contents
1. **Overview**
2. **Code Structure**
   - `async_setup_entry`
   - `AdaptiveCoverSwitch` Class
3. **Configuration Options**
4. **Switch Types**
5. **Methods and Properties**
6. **Logging and Debugging**
7. **Usage Examples**

---

### 1. Overview

The Adaptive Cover Switch platform allows users to control adaptive covers through switches in Home Assistant. These switches can toggle various features such as manual override, climate mode, and sensor-based controls (e.g., temperature, lux, and irradiance).

The platform is designed to work with the `AdaptiveDataUpdateCoordinator`, which manages the state and updates for the adaptive cover entities.

---

### 2. Code Structure

#### `async_setup_entry`

This function is the entry point for setting up the switch platform. It is called when the integration is initialized in Home Assistant.

- **Parameters:**
  - `hass`: The Home Assistant instance.
  - `config_entry`: The configuration entry for the integration.
  - `async_add_entities`: A callback to add entities to the platform.

- **Functionality:**
  - Retrieves the `AdaptiveDataUpdateCoordinator` from the Home Assistant data store.
  - Creates instances of `AdaptiveCoverSwitch` for different switch types (e.g., manual override, climate mode, etc.).
  - Adds the switches to Home Assistant based on the configuration options.

#### `AdaptiveCoverSwitch` Class

This class represents a custom switch entity for the Adaptive Cover integration. It inherits from `CoordinatorEntity`, `SwitchEntity`, and `RestoreEntity`.

- **Attributes:**
  - `_attr_has_entity_name`: Indicates that the entity has a name.
  - `_attr_should_poll`: Indicates that the entity does not need to poll for updates.
  - `_name`: The name of the entity.
  - `_state`: The current state of the switch (on/off).
  - `_key`: A unique key identifying the switch type.
  - `_device_name`: The name of the device associated with the switch.
  - `_switch_name`: The name of the switch.
  - `_initial_state`: The initial state of the switch when it is first added.
  - `_attr_unique_id`: A unique identifier for the switch.
  - `_device_id`: The unique identifier of the device.
  - `_attr_device_info`: Information about the device associated with the switch.

- **Methods:**
  - `__init__`: Initializes the switch with the provided configuration and coordinator.
  - `name`: Returns the name of the entity.
  - `async_turn_on`: Turns the switch on and updates the coordinator.
  - `async_turn_off`: Turns the switch off and updates the coordinator.
  - `async_added_to_hass`: Restores the state of the switch when it is added to Home Assistant.

---

### 3. Configuration Options

The following configuration options are used in the code:

- `CONF_CLIMATE_MODE`: Enables or disables climate mode.
- `CONF_ENTITIES`: A list of entities associated with the adaptive cover.
- `CONF_IRRADIANCE_ENTITY`: The entity ID for irradiance sensing.
- `CONF_LUX_ENTITY`: The entity ID for lux sensing.
- `CONF_OUTSIDETEMP_ENTITY`: The entity ID for outside temperature sensing.
- `CONF_SENSOR_TYPE`: The type of sensor (e.g., "cover_blind", "cover_awning", "cover_tilt").
- `CONF_WEATHER_ENTITY`: The entity ID for weather data.

---

### 4. Switch Types

The following switch types are supported:

- **Manual Override**: Allows manual control of the adaptive cover.
- **Toggle Control**: Enables or disables adaptive control.
- **Climate Mode**: Enables or disables climate-based control.
- **Outside Temperature**: Toggles the use of outside temperature data.
- **Lux**: Toggles the use of lux data.
- **Irradiance**: Toggles the use of irradiance data.

---

### 5. Methods and Properties

#### `__init__`

- **Purpose:** Initializes the switch with the provided configuration and coordinator.
- **Parameters:**
  - `config_entry`: The configuration entry for the integration.
  - `unique_id`: A unique identifier for the switch.
  - `switch_name`: The name of the switch.
  - `initial_state`: The initial state of the switch.
  - `key`: A unique key identifying the switch type.
  - `coordinator`: The `AdaptiveDataUpdateCoordinator` instance.
  - `device_class`: The device class of the switch (optional).

#### `name`

- **Purpose:** Returns the name of the entity.
- **Returns:** A string representing the name of the entity.

#### `async_turn_on`

- **Purpose:** Turns the switch on and updates the coordinator.
- **Parameters:**
  - `**kwargs`: Additional arguments (e.g., `added` to indicate if the switch is being added to Home Assistant).

#### `async_turn_off`

- **Purpose:** Turns the switch off and updates the coordinator.
- **Parameters:**
  - `**kwargs`: Additional arguments (e.g., `added` to indicate if the switch is being added to Home Assistant).

#### `async_added_to_hass`

- **Purpose:** Restores the state of the switch when it is added to Home Assistant.
- **Functionality:** Checks the last state of the switch and sets it accordingly.

---

### 6. Logging and Debugging

The code uses the `_LOGGER` instance for logging and debugging purposes. Log messages are generated when the switch is added to Home Assistant and when its state is restored.

---

### 7. Usage Examples

To use the Adaptive Cover Switch platform, you need to configure the integration in your `configuration.yaml` file and ensure that the necessary entities (e.g., temperature, lux, irradiance) are available in Home Assistant.

Example configuration:

```yaml
adaptive_cover:
  name: Living Room Blinds
  sensor_type: cover_blind
  climate_mode: true
  weather_entity: weather.home
  outsidetemp_entity: sensor.outside_temperature
  lux_entity: sensor.living_room_lux
  irradiance_entity: sensor.living_room_irradiance
```

Once configured, the switches will be available in Home Assistant, allowing you to control the adaptive cover behavior.

---

This documentation provides a comprehensive overview of the Adaptive Cover Switch platform code. For further details, refer to the Home Assistant documentation on custom integrations and switch entities.