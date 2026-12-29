# Zigbee2MQTT (zigbee-on-host R20 patch)

Home Assistant add-on repository with one add-on: the official
[Zigbee2MQTT add-on](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) image,
with a one-line patch to [zigbee-on-host](https://github.com/Nerivec/zigbee-on-host):
the coordinator advertises Zigbee stack compliance revision **20** instead of 22.

Why: zigbee-on-host advertises revision 22 but cannot complete the R21+
Trust Center link key update, so R21+ devices (Philips Hue, EmberZNet) leave
the network about 15 s after joining. See
[Nerivec/zigbee-on-host#137](https://github.com/Nerivec/zigbee-on-host/issues/137).

Trade-off: joined devices keep the global Trust Center link key.

Updating: change the version in `zigbee2mqtt-zoh-r20/build.yaml` and
`zigbee2mqtt-zoh-r20/config.json`. The build fails if the patched line is not
found, so it never runs unpatched silently.

Based on the official add-on configuration (Apache-2.0).
