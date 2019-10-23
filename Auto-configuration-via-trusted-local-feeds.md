**THIS PAGE IS UNDER CONSTRUCTION**

Please follow [this PR](https://github.com/FORTH-ICS-INSPIRE/artemis/pull/254) until further notice.
Updates soon!

The workflow to enable auto-config is the following:

1. First, connect ARTEMIS exabgp container with your local feed, following the steps in [this wiki section](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki#receiving-bgp-feed-from-local-routerroute-reflectorbgp-monitor-via-exabgp).

2. Then, you may start with a minimal configuration file as follows:
```
prefixes: {}
monitors:
  riperis: [''] # by default this uses all available monitors
  bgpstreamlive:
    - routeviews
    - ris
  betabmp:
    - betabmp
  exabgp:
    - ip: exabgp # this will automatically be resolved to the exabgp container's IP
      port: 5000 # default port
      autoconf: "true"
asns: {}
rules: []
```

3. Since you have enabled the `autoconf` flag in exabgp, all prefix originations of the form:
```
Prefix: [Origin_ASN]
```
(even with path prepending) will be processed by ARTEMIS as legal advertisements.
Note that prefix originations from other ASNs (i.e., with hop-count on the prepending-clean path more than 1) will be ignored, so that only your origins are actually registered.