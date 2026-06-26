## [v2.1.1](https://github.com/goodix-ble/GR551x.SDK/releases/tag/v2.1.1)

> GR5515 Official SDK v2.1.1, Released By Goodix

### 1. System

1. Fixed a boot failure when the firmware was located at a higher Flash address.
2. Fixed an issue where the App timer module abnormally lost timers and triggered exceptions.
3. Fixed a timeout risk when app_timer was started from within an interrupt.
4. Fixed an issue where dfu_fw_image_info_get could not correctly retrieve image info for signed firmware.
5. In single-bank upgrade mode, added recognition of the advertising scheme via advertising data when reconnecting to the small-firmware advertisement.
6. Added an API to return IO status, which can be used to troubleshoot IO leakage (checking whether the IO configuration matches the PCB design).
7. Aligned the wchar_t type used by the app_crypto library with the compiler version of ble_sdk.a, avoiding a mismatch where one is 16-bit and the other is 32-bit.
8. Added a MAC file for IAR debugging.
9. Fixed an issue where the BLE scanner module entered a while loop when scanning extended advertisements with long data (>255 bytes).

### 2. Drivers

1. Fixed an interrupt-loss issue when multiple AON_GPIOs triggered interrupts consecutively under specific timing conditions.

### 3. Bluetooth LE

1. Fixed an issue where BLE event conflicts could not be handled by priority when interrupts were frequently enabled/disabled.
2. Added the ble_sec_send_pair_req API. After the master calls this API, the pairing procedure is re-initiated regardless of whether the peer device is already bonded.
3. Fixed an issue where the master's connection-establishment information was overwritten by the slave's new connection event before it was reported, causing the application to receive two identical connection events.
4. Fixed a system fault that occurred when duplicate filtering was configured for scanning.
5. Improved scanning efficiency.
6. The BLE SDK now supports pairing by default.
7. Fixed an issue where an abnormal connection-complete event (with all connection information set to 0) was reported when updating connection parameters via L2CAP.
8. Fixed incorrect address distribution during pairing in multi-slave scenarios when privacy is disabled.
9. Fixed a timing issue where, in certain scenarios, the advertising-stop event was reported before the connection event after the advertisement was connected.
10. Fixed a consistently reproducible "key missing" issue when the bond count configuration was changed back and forth.
11. Fixed an issue where the SDK entered an assert when the advertising data length was misconfigured.
12. Optimized the interactive frequency-hopping algorithm selection.
13. Fixed a hardfault when getting TX power in sleep mode.
14. Removed the restriction that the whitelist cannot be modified while a service is currently using it.
15. Fixed an issue where the single-carrier frequency offset did not meet expectations under the "send modulated wave + stop modulated wave + send single carrier" sequence.
16. Fixed an issue where enabling both notify and indicate CCCD permissions simultaneously on the GATT client did not take effect.
17. Added support for SC multi-slave, including any combination of public and static addresses.
18. Fixed concurrent SC pairing failures over multiple links.
19. Fixed an infinite loop during scanning in certain scenarios (when advertising data does not comply with the spec).
20. Fixed an issue where the GATT client could not distinguish between service-discovery failure and service-discovery completion (success).
21. Fixed abnormal disconnection on asymmetric PHY connections.
22. Fixed an issue where calling app_dtm_tx_single_carrier_start did not actually start single-carrier transmission.
23. Fixed a low-probability service-discovery failure in multi-slave scenarios.

***


## [v2.1.0](https://github.com/goodix-ble/GR551x.SDK/releases/tag/v2.1.0)

> GR5515 Official SDK v2.1.0, Released By Goodix

### 1. System

1. Reconstructed the SDK project architecture to a certain extent, and added ble.c to the projects.
2. Added an API to retrieve the system reset reason.
3. Improved the sleep timing accuracy for pwr_mgmt_ultra_sleep.
4. Resolved the sleep and wakeup exceptions in ultra deep sleep mode.
5. Resolved occasional reset in high temperature scenarios.
6. Resolved the dual-driver DFU failures in encryption and signature verification environments.
7. Decoupled the implementation of SDK components from the specific OS source code.
8. Upgraded IAR IDE (V9.40.1 and later versions required).

### 2. Drivers

1. Resolved the exception that ITM printing did not work.
2. Added register operation APIs to the internal Flash.
3. Optimized the I2C driver.
4. Optimized the ADC driver, and resolved the exceptional stop and timeout block in multi-channel sampling scenarios.
5. Optimized the PWM driver.
6. Resolved the UART MUX exceptions.
7. Resolved the reset failures caused by RAM conflicts for hal_nvic_system_reset().

### 3. Bluetooth LE

1. Optimized the RF performance.
2. Fixed the disconnection issue caused by parameter update at Bluetooth LE 2M PHY.
3. Optimized the MAC address de-duplication algorithm.
4. Resolved the hardfault exception caused by an LCP EOF event, and supported –20 dB LCP TX power.
5. Resolved DFU exceptions in multi-connection scenarios.
6. Improved the PMU calibration strategy, and fixed the disconnection issue of Bluetooth LE.
7. Improved the stability of Bluetooth LE in multi-connection scenarios.

***

## [v2.0.2](https://github.com/goodix-ble/GR551x.SDK/releases/tag/v2.0.2)

> GR551x Official SDK v2.0.2, Released By Goodix

### 1. System

1. Supported GCC Hardware Floating Point Unit.
2. Enhanced stability at both high and low temperatures.
3. Reduced the overhead of the main stack in C.
4. Optimized the PMU calibration strategy.
5. Optimized the calibration mechanism in the SDK. For ICs with large frequency offsets, calibration will be performed with higher frequency.
6. Fixed a bug that could cause reduction in voltage supplied to SRAM due to a large gap between AON LDO voltage and Digcore voltage.
7. Reduced the code size of the template project compiled in GCC.

### 2. Drivers

1. Added an AON WDT API to read the reset flag
2. Fixed a bug that could cause hal_uart_get_state unable to return correct TX state which might lead to wait for
a timeout or asynchronous reception completion before exiting app_uart_flush.
3. Fixed a bug that could cause errors during ADC multi-channel sampling, and enhanced stability of the ADC driver.
4. Fixed a bug that could cause an error in C++ compilation for HAL and LL drivers.
5. Fixed a bug where hal_adc_start_dma was non-reentrant.
6. Fixed a bug that could cause hal_pwm_update_freq unable to output PWM waveforms in some scenarios.
7. Fixed a bug that could cause operation in blocking state due to timeout of hal_adc_poll_for_conversion.
8. Fixed a bug that could cause impact on UART RX due to MSIO de-initialization

### 3. Bluetooth LE

1. Fixed a bug about the compatibility that occurred when a mobile phone acted as GATT Client to search services on another mobile phone.
2. Fixed a bug that could cause failure to enable advertising in a connection complete event.
3. Fixed a bug about compatibility of 2M PHY on some mobile phones.

### 4. Examples and Libraries

1. Added an implementation mechanism to the ADC driver to measure the temperature and vbattery of the SoC