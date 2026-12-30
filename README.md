# Zigbee2MQTT (zigbee-on-host R20 patch)

Home Assistant add-on repository with one add-on: the official
[Zigbee2MQTT add-on](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) image,
with two small patches to [zigbee-on-host](https://github.com/Nerivec/zigbee-on-host):

1. The coordinator advertises Zigbee stack compliance revision **20** instead of 22.
2. The state save buffer is sized generously, so the periodic save cannot overflow.

Why: zigbee-on-host advertises revision 22 but cannot complete the R21+
Trust Center link key update, so R21+ devices (Philips Hue, EmberZNet) leave
the network about 15 s after joining. See
[Nerivec/zigbee-on-host#137](https://github.com/Nerivec/zigbee-on-host/issues/137).

Trade-off: joined devices keep the global Trust Center link key.

Why patch 2: `saveState()` sizes its buffer from `estimateTLVStateSize()`,
which assumes about five source routes per device. A device that reports many
distinct route records (seen with an old Hue LTW001) pushes the state past that
estimate. `writeUInt8` then throws `ERR_OUT_OF_RANGE` in the periodic save timer,
uncaught, and Zigbee2MQTT crashes every minute or so.

Updating: change the version in `zigbee2mqtt-zoh-r20/build.yaml` and
`zigbee2mqtt-zoh-r20/config.json`. The build fails if a patched line is not
found, so it never runs unpatched silently.

Based on the official add-on configuration (Apache-2.0).
