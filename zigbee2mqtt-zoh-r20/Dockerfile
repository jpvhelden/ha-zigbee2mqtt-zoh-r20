ARG BUILD_FROM
FROM $BUILD_FROM

# Workaround for https://github.com/Nerivec/zigbee-on-host/issues/137
# zigbee-on-host advertises stackComplianceRevision 22 but cannot complete the
# R21+ Trust Center link key update, so R21+ joiners (Hue, EmberZNet) leave ~15 s
# after joining. Advertise revision 20 so joiners take the pre-R21 path.
# The build fails if the expected line is not found (e.g. after an upstream change).
RUN set -e; \
    files=$(find /app/node_modules -path '*zigbee-on-host/dist/zigbee-stack/descriptors.js'); \
    test -n "$files"; \
    for f in $files; do \
      sed -i 's/((22 << 9) & 0xfe00)/((20 << 9) \& 0xfe00)/' "$f"; \
      grep -q '((20 << 9) & 0xfe00)' "$f"; \
      echo "patched: $f"; \
    done

# Workaround: zigbee-on-host's saveState() sizes its buffer with
# estimateTLVStateSize(), which assumes ~5 source routes per device. Devices that
# report many distinct route records (seen with an old Hue LTW001, pre-R21) push the
# real state past that estimate; writeUInt8 then throws ERR_OUT_OF_RANGE inside the
# periodic save timer, which is uncaught and crashes Zigbee2MQTT every ~60-80 s.
# Allocate a generous buffer instead; only the used part is written to disk.
RUN set -e; \
    files=$(find /app/node_modules -path '*zigbee-on-host/dist/zigbee-stack/stack-context.js'); \
    test -n "$files"; \
    for f in $files; do \
      sed -i 's/const state = Buffer.allocUnsafe(estimatedSize);/const state = Buffer.allocUnsafe(Math.max(estimatedSize * 4, 262144));/' "$f"; \
      grep -q 'Buffer.allocUnsafe(Math.max(estimatedSize \* 4, 262144))' "$f"; \
      echo "patched: $f"; \
    done
