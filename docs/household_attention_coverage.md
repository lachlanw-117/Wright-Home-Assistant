# Household attention coverage

Generated from `attention/sources.yaml` by `tools/build_attention_controls.py`. Do not edit by hand.

| Device | Condition | Physical entities | Starting routes | Phone delay |
|---|---|---|---|---|
| Fridge | A fridge connection is offline | `switch.kitchen_fridge_power_plug`<br>`number.refrigerator_fridge_temperature` | HA dashboard, TV screensaver, Lachlan home + away, Nic home + away | 0 seconds |
| Dyson | Dyson is offline | `fan.purifier_hot_cool_de_nox` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| TV lights | TV lights are offline | `light.living_room_tv_light_1`<br>`light.living_room_tv_light_2` | HA dashboard, TV screensaver | 900 seconds |
| Dining-table lights | Dining-table lights are offline | `light.living_room_dining_table_light_1`<br>`light.living_room_dining_table_light_2` | HA dashboard, TV screensaver | 900 seconds |
| Basketball-hoop lights | Basketball-hoop lights are offline | `light.living_room_basketball_hoop_light_1`<br>`light.living_room_basketball_hoop_light_2` | HA dashboard, TV screensaver | 900 seconds |
| Internet | Internet connection is offline or its status is unavailable | `binary_sensor.archer_ax73_wan_status` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Washing machine | Washing machine is offline | `sensor.washer_current_status` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Dishwasher | Dishwasher status is unavailable | `sensor.dishwasher_current_status` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Kiosk phone | Kiosk phone reports it is off Wi-Fi | `sensor.iphone_8_connection_type` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Washing machine | Washing finished | `event.washer_notification` | HA dashboard, TV screensaver, Lachlan home + away, Nic home + away | 0 seconds |
| Dishwasher | Dishwasher finished | `event.dishwasher_notification` | HA dashboard, TV screensaver, Lachlan home + away, Nic home + away | 0 seconds |
| Dishwasher | Dishwasher is ready to unload | `binary_sensor.dishwasher_ready_to_unload` | HA dashboard, TV screensaver | 0 seconds |
| Dishwasher | Dishwasher rinse aid needs refilling | `binary_sensor.dishwasher_rinse_refill_needed` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Dishwasher | Dishwasher needs a cleaning cycle | `binary_sensor.dishwasher_machine_clean_reminder` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Dishwasher | Dishwasher reported an error | `event.dishwasher_error` | HA dashboard, TV screensaver, Lachlan home + away, Nic home + away | 0 seconds |
| Washing machine | Washer needs a cleaning cycle | `sensor.washer_cycles` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Backups | A backup failed; check backup settings and destinations | `event.backup_automatic_backup`<br>`sensor.backup_last_successful_automatic_backup` | HA dashboard, TV screensaver, Lachlan home + away | 900 seconds |
| Updates | Updates are available | `update.home_assistant_supervisor_update`<br>`update.home_assistant_core_update`<br>`update.home_assistant_operating_system_update`<br>`update.matter_server_update`<br>`update.file_editor_update`<br>`update.openthread_border_router_update`<br>`update.terminal_ssh_update`<br>`update.bravia_ambient_photo_host_update`<br>`update.apexcharts_card_update`<br>`update.bureau_of_meteorology`<br>`update.raspberry_pi_5_firmware`<br>`update.kids_room_kids_tv_plug_firmware`<br>`update.living_room_ikea_blind_button_firmware`<br>`update.bathroom_red_button_firmware`<br>`update.ensuite_button_firmware`<br>`update.kitchen_fridge_power_plug_firmware`<br>`update.book_case_window_firmware`<br>`update.tv_window_firmware`<br>`update.middle_window_firmware`<br>`update.in_front_of_sink_firmware`<br>`update.living_room_tradfri_firmware`<br>`update.kitchen_fridge_ikea_button_x_4_firmware`<br>`update.laundry_led_strip_firmware`<br>`update.laundry_laundry_switch_firmware`<br>`update.internet_plug_firmware`<br>`update.split_system_finger_bot_firmware`<br>`update.kids_room_kids_bedroom_button_firmware`<br>`update.bedroom_main_bedroom_button_firmware`<br>`update.kids_room_lucys_switch_firmware`<br>`update.living_room_kiosk_phone_charger_firmware`<br>`update.living_room_usb_plug_firmware`<br>`update.living_room_tv_light_1_firmware`<br>`update.living_room_tv_light_2_firmware`<br>`update.kids_room_kids_bedroom_light_1_firmware`<br>`update.kids_room_kids_bedroom_light_2_firmware`<br>`update.living_room_basketball_hoop_light_1_firmware`<br>`update.living_room_basketball_hoop_light_2_firmware`<br>`update.living_room_dining_table_light_1_firmware`<br>`update.living_room_dining_table_light_2_firmware` | HA dashboard, TV screensaver | 0 seconds |
| Kitchen lights | Kitchen lights are offline | `light.bench`<br>`light.dish_rack`<br>`light.pantry`<br>`light.stove` | HA dashboard, TV screensaver | 900 seconds |
| Kitchen entrance | Kitchen entrance light is offline | `light.entrance` | HA dashboard, TV screensaver | 900 seconds |
| Ensuite lights | Ensuite lights are offline | `light.toilet`<br>`light.mirror`<br>`light.shower` | HA dashboard, TV screensaver | 900 seconds |
| Bathroom lights | Bathroom lights are offline | `light.centre`<br>`light.sink` | HA dashboard, TV screensaver | 900 seconds |
| Main-bedroom lights | Main-bedroom lights are offline | `light.in_front_of_sink`<br>`light.living_room_tradfri` | HA dashboard, TV screensaver | 900 seconds |
| Kids’ bedroom lights | Kids’ bedroom lights are offline | `light.kids_room_kids_bedroom_light_1`<br>`light.kids_room_kids_bedroom_light_2` | HA dashboard, TV screensaver | 900 seconds |
| Laundry light | Laundry light is offline | `light.laundry_led_strip` | HA dashboard, TV screensaver | 900 seconds |
| Black fan | Black fan is offline | `fan.living_room_black_fan` | HA dashboard, TV screensaver | 900 seconds |
| Kids’ TV plug | Kids’ TV plug is offline | `switch.kids_room_kids_tv_plug` | HA dashboard, TV screensaver | 900 seconds |
| Internet plug | Internet plug is offline | `switch.internet_plug` | HA dashboard, TV screensaver | 900 seconds |
| Kiosk charger | Kiosk charger is offline | `light.living_room_usb_plug_c` | HA dashboard, TV screensaver | 900 seconds |
| Air-conditioner FingerBot | Air-conditioner FingerBot is offline | `switch.split_system_finger_bot` | HA dashboard, TV screensaver | 900 seconds |

## Grouping and limits

- Availability groups watch physical members: any unavailable member creates one item; every member must be valid to clear it. Ordinary off states are healthy.
- Kitchen lights are bench, dish rack, pantry and stove. Entrance is separate, pending physical switch confirmation.
- Unknown data means incomplete coverage; it does not prove a fault or clear an existing fault. Blind availability rows are excluded; blind firmware stays in grouped Updates.
- Phone delays begin at fault detection. Decisions are consumed once per occurrence, including when routes are disabled; enabling later does not replay a backlog.
- Kiosk Wi-Fi uses Connection Type; reports older than 15 minutes are uncertain. Phone home/away routing uses fresh GPS and matching fresh kiosk Wi-Fi evidence after startup; never Wi-Fi absence alone.
- Both home and away switches on means always, even with unknown presence; either alone requires matching evidence. Current phone choices are copied once, not changed to home-only automatically.
- Excluded: Dad’s desk, battery alarms, remotes without reliable heartbeats, duplicate room groups/control channels and optional cloud connectivity.
- Black-fan availability does not prove physical oscillation; FingerBot availability does not prove the air conditioner responded.
- New starting routes require approved setup. Regeneration never changes restored runtime preferences.
