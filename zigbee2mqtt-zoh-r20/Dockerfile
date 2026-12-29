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
