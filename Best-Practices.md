**DISCLAIMER: This page is under construction.**

## Location and Addressing

ARTEMIS is a locally deployed real-time BGP prefix hijacking monitoring, detection and mitigation tool.
When the IP address of the server on which ARTEMIS is running is affected by a hijack (e.g., routing to blackholes, etc.), the connectivity with the external (publicly available) monitors such as RIPE RIS, RouteViews and CAIDA BMP feeders might be hindered, rendering ARTEMIS "blind". We recommend the following countermeasures against this scenario:
1. Connect ARTEMIS also to a local monitor, using e.g., its exaBGP interface. This will ensure that even if the public monitors cannot be reached, information about BGP updates reaching your network will still reach ARTEMIS (for example, this might detect malicious BGP sub-prefix hijacks on the prefix where ARTEMIS itself is running).
2. Deploy redundant instances of ARTEMIS running in at least two different (disjoint) prefixes, to lower the probability of such an event happening.
3. Use private (or in general, internal) IPs for reaching ARTEMIS and connecting to a local monitor. The public-facing interfaces are primarily needed for communicating with external monitors.
4. TBD

## Auto-cleaning

Use the `DB_AUTOCLEAN` env variable to automatically clean up benign BGP updates more than e.g., 24 hours old (units: hours, see [this page](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki/Environment-variables). This will also clean up unprocessed BGP updates that were generated from the monitor when the detector was OFF, or excess updates that arose during severe load periods and overwhelmed the detector.

## Excess load: Use multiple detectors/db access modules

See [this page](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki#invoking-multiple-detectorsdb-clients-optional). However pay also attention to the RAM requirements of the extra modules (see [here](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki#memory-requirements))

## Dormant hijacks
By default ARTEMIS will consider all unresolved/unignored/non-withdrawn/non-outdated hijacks as "ongoing". You can set the `DB_HIJACK_DORMANT` flag; if an alert has not received BGP updates within the last `DB_HIJACK_DORMANT` hours, it will consider it as "dormant" and will restore it to fully ongoing if this changes.