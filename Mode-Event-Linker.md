# Design
The mode event linker listens to a number of events. Based on a list with mode id's linked to event ids a event is exited or entered.

In the [[Marker Config Manager]] is a list stored of mode id and [[Marker events]] pairs.

Each mode cannot have the same enter and exit event.
Each mode cannot have duplicate events for enter or exit.

## Software component diagram
![Mode Event Linker-2024-06-18-10-00-23](https://github.com/neotje/esp-neo-miata-reflector/assets/22132979/e8c36417-1d9e-4639-8338-c04a4f666df4)

## Flow diagram
![image](https://github.com/neotje/esp-neo-miata-reflector/assets/22132979/d31df82d-0839-4025-a1fe-d8aa67d6d22c)

## Data structure
```c
typedef enum {
	ENTER_ACTION,
	EXIT_ACTION
} mode_event_link_action_t;

typedef struct {
	uint8_t mode_id;
	int32_t event_id;
	mode_event_link_action_t action;
} __attribute__((packed)) mode_event_link_t;
```

### Config
`mode_event_link_t[]` mode_event_links; (item count is datasize / sizeof(mode_event_link_t))
## Function headers
### *public:*
```c
esp_err_t mode_event_linker_init();

esp_err_t mode_event_linker_add(uint8_t mode_id, int32_t event_id, mode_event_link_action_t action);

esp_err_t mode_event_linker_remove(uint8_t mode_id, int32_t event_id, mode_event_link_action_t action);

esp_err_t mode_event_linker_post(int32_t event_id, const void* event_data, size_t event_data_size);
```
### *private:*
```c
void mode_event_linker_handler(void* args, esp_event_base_t base, int32_t id, void* event_data);

void mode_event_linker_config_update_handler(void* args, esp_event_base_t base, int32_t id, void* event_data);

esp_err_t mode_event_linker_load();

esp_err_t mode_event_linker_save();
```