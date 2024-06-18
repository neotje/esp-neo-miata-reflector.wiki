# Design
## Requirements
- Saved data is persistent
- Key-value pair data
- Update event to notify of any changes to the config.
- Subscribe to update event.
- Event contains data about the key that is updated.
- Use ESP32 event loop to trigger events.
- keys are pre determined (see [[#NVS]])

## Diagrams
component diagram:

![Marker Config Manager-2024-06-18-10-23-00](https://github.com/neotje/esp-neo-miata-reflector/assets/22132979/a7f2e01b-10a5-4870-9d0e-f3ade0eb6399)

set config key activity diagram:

![Marker Config Manager-2024-06-18-10-23-23](https://github.com/neotje/esp-neo-miata-reflector/assets/22132979/c45087a8-b0f9-4278-9991-41ae9fa3c0f8)

## Functions
### *public:*
```c
esp_err_t config_manager_init();

esp_err_t config_manager_set_u8(const char* namespace, const char* key, uint8_t value);
esp_err_t config_manager_get_u8(const char* namespace, const char* key, uint8_t* out);

esp_err_t config_manager_set_u16(const char* namespace, const char* key, uint16_t value);
esp_err_t config_manager_get_u16(const char* namespace, const char* key, uint16_t* out);

esp_err_t config_manager_set_blob(const char* namespace, const char* key, const void* value, size_t length);
esp_err_t config_manager_get_blob(const char* namespace, const char* key, const void* out, size_t* length);

esp_err_t config_manager_register_update_handler(esp_event_handler_t event_handler, esp_event_handler_instance_t* instance);
esp_err_t config_manager_unregister_update_handler(esp_event_handler_instance_t instance);

```
### *private:*
post update event to the event loop with namespace and key in a struct as event data.
```c
esp_err_t trigge_update_event(const char* namespace, const char* key);
```

## NVS
- #### Namespace
	- *datatype* **Key**: `default value` comment
- #### modeEventLinker
	- *blob* **links**: ``
- #### blinkerMode
	- *blob* **enter**: `[6]`; array of `uint8_t` [[Marker events]]
	- *blob* **exit**: `[7]`; array of `uint8_t` [[Marker events]]
	- *uint8_t* **brightness**: `255`; 0-255
	- *blob* **colors**: `[#d05d28]`; array of `uint32_t` 
	- *uint8_t* **style**: `1`; [[Marker blinking mode#Blinking styles]]
	- *uint8_t* **intervalMode**: `1`; [[Marker blinking mode#Blinking interval]]
	- *uint16_t* **intervalValue**: `500`;
- #### runningMode
	- *blob* **enter**: `[4]`; array of `uint8_t` [[Marker events]]
	- *blob* **exit**: `[5]`; array of `uint8_t` [[Marker events]]
	- *uint8_t* **brightness**: `255`; 0-255
	- *blob* **colors**: `[#ffffff]`; array of `uint32_t` 
- #### blinkerSource
	- *uint8_t* **sense**: `1`
	- *uint16_t* **interval**: `500`; To store measured interval value.
- #### sense
	- *int32_t* **threshold1**: `100`; 
	- *int32_t* **threshold2**: `100`;


| key           | type      | encoding | value    |
| ------------- | --------- | -------- | -------- |
| blinkerMode   | namespace |          |          |
| enter         | data      | hex2bin  | 06       |
| exit          | data      | hex2bin  | 07       |
| brightness    | data      | u8       | 255      |
| priority      | data      | u8       | 2        |
| colors        | data      | hex2bin  | 00d05d28 |
| style         | data      | u8       | 1        |
| intervalMode  | data      | u8       | 1        |
| intervalValue | data      | u16      | 500      |
| runningMode   | namespace |          |          |
| enter         | data      | hex2bin  | 04       |
| exit          | data      | hex2bin  | 05       |
| brightness    | data      | u8       | 255      |
| priority      | data      | u8       | 1        |
| colors        | data      | hex2bin  | 00ffffff |
| blinkerSource | namespace |          |          |
| sense         | data      | u8       | 1        |
| interval      | data      | u16      | 500      |
| sense         | namespace |          |          |
| threshold1    | data      | u32      | 100      |
| threshold2    | data      | u32      | 100      |
