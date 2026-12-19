# 2026-12-19: Local diagnostics cockpit and Arduino USB recovery

**Evidence:** builder-operated tests on the physical Raspberry Pi and Arduino. The builder shared cockpit results and serial verification output. This is a milestone report, not a packaged firmware or cockpit release.

## What works

- **Violet Pulse cockpit:** local Pi telemetry displays CPU temperature, uptime, available memory, and a recent temperature trace. It distinguishes missing readings from live ones.
- **Local checkup and Investigate:** an Ollama/Qwen summary ran alongside real readings. The builder confirmed the health investigation ran; its exact model-versus-fallback path was not separately captured.
- **Boot startup:** the builder restarted the Pi, reported all three services active (health feed, local model runtime, and cockpit), and opened the cockpit without launching each service manually.
- **Controller evidence:** the updated cockpit opens at the existing local address. The controller card distinguishes USB absence, detected hardware without a fresh reply, and a recent acknowledgement. The complete card state transition has not been separately captured on the physical Pi.

## Bench test: disconnect and recover the Arduino link

Motor power was disconnected for the serial test. The Pi detected the Arduino over USB, submitted the existing stop request, and received a new firmware acknowledgement. With the USB cable unplugged, the adapter was reported unavailable. After reconnection, the Pi repeated the test and received a fresh acknowledgement, without reflashing the board.

| Stage | Observed |
| --- | --- |
| Connected | Arduino returned a fresh acknowledgement |
| USB disconnected | Pi reported the adapter unavailable |
| USB reconnected | Arduino returned a new acknowledgement |

Opening a serial connection or seeing the adapter is not proof the firmware replied. In turn, a firmware acknowledgement is not proof the wheels physically stopped. The cockpit does not send drive commands or poll the Arduino itself.

## Next milestone

Add a **read-only ROS 2 diagnostics bridge** for Pi health and controller evidence. Record and replay a real disconnect/recovery sequence. ROS 2, phone/iPad control, a motor-side watchdog, and autonomous driving are not complete. Exact running firmware and a sanitized reproducible demo are still to be archived.

[Previous physical drive milestone](2026-11-04-pi-forward-confirmed.md)
