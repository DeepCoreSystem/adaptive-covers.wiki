### Documentation for the Adaptive Cover Binary Sensor Platform

This documentation provides an overview of the code for the **Binary Sensor platform** in the **Adaptive Cover integration**. The binary sensor platform is responsible for creating and managing binary sensors that provide information about the state of the Adaptive Cover system.

---

### **Overview**
The binary sensor platform consists of two main components:
1. **`async_setup_entry`**: A function that sets up the binary sensors when the integration is initialized.
2. **`AdaptiveCoverBinarySensor`**: A class that represents a binary sensor entity for the Adaptive Cover integration.

---

### **Imports**
The code imports the following modules and classes:
- **`Mapping` and `Any`**: For type hints.
- **`BinarySensorDeviceClass` and `BinarySensorEntity`**: From Home Assistant's binary sensor component, used to define the binary sensor's behavior and device class.
- **`ConfigEntry`**: Represents the configuration entry for the integration.
- **`HomeAssistant`**: The core Home Assistant instance.
- **`DeviceInfo`**: Used to define device information for the binary sensor.
- **`AddEntitiesCallback`**: A callback function to add entities to Home Assistant.
- **`CoordinatorEntity`**: A base class for entities that use a data coordinator.
- **`CONF_SENSOR_TYPE` and `DOMAIN`**: Constants specific to the Adaptive Cover integration.
- **`AdaptiveDataUpdateCoordinator`**: A custom coordinator for managing data updates.

---

### **`async_setup_entry` Function**
This function is called when the integration is set up. It initializes and adds the binary sensors to Home Assistant.

#### **Parameters**
- **`hass`**: The Home Assistant instance.
- **`config_entry`**: The configuration entry for the integration.
- **`async_add_entities`**: A callback function to add entities to Home Assistant.

#### **Functionality**
1. Retrieves the data coordinator from `hass.data` using the `DOMAIN` and `config_entry.entry_id`.
2. Creates two binary sensors:
   - **`binary_sensor`**: Represents the "Sun Infront" state with the `MOTION` device class.
   - **`manual_override`**: Represents the "Manual Override" state with the `RUNNING` device class.
3. Adds the binary sensors to Home Assistant using `async_add_entities`.

---

### **`AdaptiveCoverBinarySensor` Class**
This class represents a binary sensor entity for the Adaptive Cover integration. It inherits from `CoordinatorEntity` and `BinarySensorEntity`.

#### **Attributes**
- **`_attr_has_entity_name`**: Set to `True` to indicate that the entity has a name.
- **`_attr_should_poll`**: Set to `False` to disable polling, as updates are handled by the coordinator.
- **`type`**: A dictionary mapping sensor types to their display names (e.g., "Vertical", "Horizontal", "Tilt").
- **`_key`**: The key used to identify the sensor in the coordinator's data.
- **`_attr_translation_key`**: The translation key for the sensor.
- **`_name`**: The name of the sensor, retrieved from the configuration entry.
- **`_device_name`**: The display name of the device, based on the sensor type.
- **`_binary_name`**: The name of the binary sensor.
- **`_attr_unique_id`**: A unique ID for the binary sensor, combining the entry ID and binary name.
- **`_device_id`**: The unique ID of the device.
- **`_state`**: The current state of the binary sensor.
- **`_attr_device_class`**: The device class of the binary sensor (e.g., `MOTION`, `RUNNING`).
- **`_attr_device_info`**: Device information, including identifiers and name.

#### **Methods**
1. **`__init__`**:
   - Initializes the binary sensor.
   - Sets up attributes and device information based on the configuration entry and provided parameters.

2. **`name`** (property):
   - Returns the name of the entity, combining the binary name and the device name.

3. **`is_on`** (property):
   - Returns `True` if the binary sensor is on, based on the coordinator's data.

4. **`extra_state_attributes`** (property):
   - Returns additional state attributes for the binary sensor.
   - If the sensor is a "manual_override" sensor, it includes a list of manually controlled entities.

---

### **Key Features**
- **Dynamic Naming**: The binary sensor's name is dynamically generated based on the configuration entry and sensor type.
- **Device Class Support**: The binary sensor supports device classes like `MOTION` and `RUNNING` for better integration with Home Assistant's UI.
- **Coordinator Integration**: The binary sensor uses a data coordinator to manage updates, ensuring efficient and consistent data handling.
- **Manual Override Attributes**: The "manual_override" sensor includes additional attributes to indicate which entities are manually controlled.

---

### **Example Usage**
When the Adaptive Cover integration is set up, two binary sensors are created:
1. **"Sun Infront"**: Indicates whether the sun is in front of the cover (device class: `MOTION`).
2. **"Manual Override"**: Indicates whether manual override is active (device class: `RUNNING`).

These sensors are added to Home Assistant and can be used in automations, scripts, or displayed in the UI.

---

### **Dependencies**
- **Home Assistant Core**: The code relies on Home Assistant's core components and entity framework.
- **Adaptive Cover Integration**: The binary sensor platform is part of the Adaptive Cover integration and depends on its coordinator and constants.

---

This documentation provides a comprehensive overview of the code and its functionality. For further details, refer to the Home Assistant developer documentation and the Adaptive Cover integration's source code.