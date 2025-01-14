The calculation logic for the **workarea distance** (referred to as `distance_shaded_area` in the code) is primarily handled in the **`calculation.py`** file, specifically within the `AdaptiveVerticalCover` and `AdaptiveHorizontalCover` classes. These classes are responsible for calculating the position of vertical blinds and horizontal awnings, respectively.

Let’s break down where and how the **workarea distance** is used in the integration:

---

### **1. `AdaptiveVerticalCover` Class (Vertical Blinds)**
The `AdaptiveVerticalCover` class calculates the height of the shadow cast by vertical blinds based on the sun's position and the workarea distance.

#### Key Code Snippet:
```python
@dataclass
class AdaptiveVerticalCover(AdaptiveGeneralCover):
    """Calculate state for Vertical blinds."""

    distance: float  # This is the workarea distance (distance_shaded_area)
    h_win: float  # Height of the window

    def calculate_position(self) -> float:
        """Calculate blind height."""
        # Calculate the height of the shadow based on the sun's elevation and workarea distance
        blind_height = np.clip(
            (self.distance / cos(rad(self.gamma))) * tan(rad(self.sol_elev)),
            0,
            self.h_win,
        )
        return blind_height

    def calculate_percentage(self) -> float:
        """Convert blind height to percentage or default value."""
        result = self.calculate_position() / self.h_win * 100
        return round(result)
```

#### Explanation:
- **`distance`**: This is the **workarea distance** (`distance_shaded_area`) provided in the configuration.
- **`h_win`**: This is the height of the window (or the maximum height the blind can extend).
- **`calculate_position`**:
  - The formula `(self.distance / cos(rad(self.gamma))) * tan(rad(self.sol_elev))` calculates the height of the shadow cast by the blind.
    - `self.gamma`: The angle between the sun's azimuth and the window's azimuth.
    - `self.sol_elev`: The sun's elevation angle.
    - `cos(rad(self.gamma))` and `tan(rad(self.sol_elev))` are trigonometric functions used to calculate the shadow height.
  - The result is clipped to ensure it doesn't exceed the window height (`self.h_win`).
- **`calculate_percentage`**:
  - Converts the calculated shadow height into a percentage of the total window height.

---

### **2. `AdaptiveHorizontalCover` Class (Horizontal Awnings)**
The `AdaptiveHorizontalCover` class extends the logic for horizontal awnings, which have additional parameters like the length of the awning and its angle.

#### Key Code Snippet:
```python
@dataclass
class AdaptiveHorizontalCover(AdaptiveVerticalCover):
    """Calculate state for Horizontal blinds."""

    awn_length: float  # Length of the awning
    awn_angle: float  # Angle of the awning

    def calculate_position(self) -> float:
        """Calculate awn length from blind height."""
        awn_angle = 90 - self.awn_angle
        a_angle = 90 - self.sol_elev
        c_angle = 180 - awn_angle - a_angle

        vertical_position = super().calculate_position()
        length = ((self.h_win - vertical_position) * sin(rad(a_angle))) / sin(
            rad(c_angle)
        )
        return length

    def calculate_percentage(self) -> float:
        """Convert awn length to percentage or default value."""
        result = self.calculate_position() / self.awn_length * 100
        return round(result)
```

#### Explanation:
- **`awn_length`**: The length of the awning.
- **`awn_angle`**: The angle at which the awning is installed.
- **`calculate_position`**:
  - Uses the shadow height calculated by the parent class (`AdaptiveVerticalCover`) to determine how much the awning should extend.
  - The formula `((self.h_win - vertical_position) * sin(rad(a_angle))) / sin(rad(c_angle))` calculates the required awning length based on the sun's position and the workarea distance.
- **`calculate_percentage`**:
  - Converts the calculated awning length into a percentage of the total awning length.

---

### **3. Where is the Workarea Distance Configured?**
The **workarea distance** is passed to the `AdaptiveVerticalCover` and `AdaptiveHorizontalCover` classes through the configuration options. This happens in the **`coordinator.py`** file, where the `get_blind_data` method assigns the correct class based on the cover type.

#### Key Code Snippet in `coordinator.py`:
```python
def get_blind_data(self, options):
    """Assign correct class for type of blind."""
    if self._cover_type == "cover_blind":
        cover_data = AdaptiveVerticalCover(
            self.hass,
            *self.pos_sun,
            *self.common_data(options),
            *self.vertical_data(options),  # This includes the workarea distance
        )
    if self._cover_type == "cover_awning":
        cover_data = AdaptiveHorizontalCover(
            self.hass,
            *self.pos_sun,
            *self.common_data(options),
            *self.vertical_data(options),  # This includes the workarea distance
            *self.horizontal_data(options),
        )
    return cover_data
```

#### Explanation:
- **`vertical_data(options)`**:
  - This method retrieves the **workarea distance** (`distance_shaded_area`) and other vertical blind parameters from the configuration options.
  - The **workarea distance** is then passed to the `AdaptiveVerticalCover` or `AdaptiveHorizontalCover` class.

---

### **4. Configuration Flow**
The **workarea distance** is configured by the user in the **`config_flow.py`** file. It is part of the options schema for vertical and horizontal covers.

#### Key Code Snippet in `config_flow.py`:
```python
VERTICAL_OPTIONS = vol.Schema(
    {
        vol.Required(CONF_HEIGHT_WIN, default=2.1): selector.NumberSelector(
            selector.NumberSelectorConfig(
                min=0.1, max=6, step=0.01, mode="slider", unit_of_measurement="m"
            )
        ),
        vol.Required(CONF_DISTANCE, default=0.5): selector.NumberSelector(
            selector.NumberSelectorConfig(
                min=0.1, max=2, step=0.1, mode="slider", unit_of_measurement="m"
            )
        ),
    }
).extend(OPTIONS.schema)
```

#### Explanation:
- **`CONF_DISTANCE`**: This is the **workarea distance** (`distance_shaded_area`).
- The user sets this value during the configuration process, and it is stored in the integration's options.

---

### **Summary**
- The **workarea distance** is used in the **`calculation.py`** file to calculate the shadow height for vertical blinds and the extension length for horizontal awnings.
- It is passed to the calculation classes (`AdaptiveVerticalCover` and `AdaptiveHorizontalCover`) through the **`coordinator.py`** file.
- The user configures the **workarea distance** in the **`config_flow.py`** file during setup.

By understanding this flow, you can modify or debug the calculation logic for the workarea distance as needed. For example, if you want to adjust how the shadow height is calculated, you would focus on the `calculate_position` method in the `AdaptiveVerticalCover` class.