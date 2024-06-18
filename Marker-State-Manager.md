Managing global state data.

# Design
## Requirement
- Key-value pairs
- Emit event on value updates with key and value data.

## Diagrams

Software component

![Marker State Manager-2024-06-18-10-54-29](https://github.com/neotje/esp-neo-miata-reflector/assets/22132979/15cd3646-462f-48e3-b8fb-10952f75cf3b)

Set value

![Marker State Manager-2024-06-18-10-55-24](https://github.com/neotje/esp-neo-miata-reflector/assets/22132979/2c8ed959-0b98-4d6d-97ed-f4b123a40b4c)

## Data structure
```c
[
	{
		const char* key;
		void* value;
		size_t size;
	}
]
```

## Functions
### *public*
```c
esp_err_t state_manager_init();

esp_err_t state_manager_set(const char* key, void* value, size_t size);
esp_err_t state_manager_get(const char* key, void** out, size_t* out_size);

esp_err_t state_manager_register_update_handler(esp_event_handler_t event_handler, esp_event_handler_instance_t* instance);
esp_err_t state_manager_unregister_update_handler(esp_event_handler_instance_t* instance);
```
### *private*
```c
esp_err_t trigger_update_event(const char* key);
esp_err_t get_entry_by_key(const char* key, state_entry_t** entry);
```