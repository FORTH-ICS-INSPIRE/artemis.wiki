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
Prefix: [Origin_ASN] ("A")
```
(even with path prepending) will be processed by ARTEMIS as legal advertisements.
Note that prefix originations from other ASNs (i.e., with hop-count on the prepending-clean path more than 1) will be ignored, so that only your origins are actually registered.
Withdrawals of the prefix will result in its removal from the configuration (together with its associated rules).
**Important: if you are using a route collector to send your routes to ARTEMIS (recommended), please configure the corresponding session to strip the ASN of the collector, in case it is sth different than your origin(s) (eBGP)**.

4. After, e.g., the following sample BGP update reaches ARTEMIS coming from your trusted RC:
```
192.168.1.0/24: [1] ("A")
```
the configuration will be auto-populated as follows:
```
prefixes:
  AUTOCONF_P_192_168_1_0_24: &AUTOCONF_P_192_168_1_0_24
  - 192.168.1.0/24
monitors:
  riperis: [''] # by default this uses all available monitors
  bgpstreamlive:
  - routeviews
  - ris
  betabmp:
  - betabmp
  exabgp:
  - ip: exabgp   # this will automatically be resolved to the exabgp container's IP
    port: 5000   # default port
    autoconf: "true"
asns:
  AUTOCONF_AS_1: &AUTOCONF_AS_1
  - 1
rules:
- prefixes:
  - *AUTOCONF_P_192_168_1_0_24
  origin_asns:
  - *AUTOCONF_AS_1
  mitigation: manual
```

5. The aforementioned process does not need any more configuration on your side besides setting up the eBGP session between your RC and ARTEMIS; however it populates rules to cover `*`|0|-|`*` hijacks. If you also want ARTEMIS to cover `*`|1|-|`*` hijacks, you need to signal it with your neighbor information. To do this, we recommend to set communities in your route maps signaling the asns (e.g., peer groups) to which you propagate the announcements coming from your own network (and not from other peers, customers or upstreams). To help you with this, we provide the following route-map configuration example that implements the requested functionality:

**TODO, TBD**

Having configured this in your BGP configuration, the neighbor info is propagated also to ARTEMIS.
After, e.g., the following sample BGP update reaches ARTEMIS coming from your trusted RC:
```
192.168.1.0/24: [1] ("A"), communities: 1:3 1:4
```
the configuration will be auto-populated as follows:
```
prefixes:
  AUTOCONF_P_192_168_1_0_24: &AUTOCONF_P_192_168_1_0_24
  - 192.168.1.0/24
monitors:
  riperis: [''] # by default this uses all available monitors
  bgpstreamlive:
  - routeviews
  - ris
  betabmp:
  - betabmp
  exabgp:
  - ip: exabgp   # this will automatically be resolved to the exabgp container's IP
    port: 5000   # default port
    autoconf: "true"
asns:
  AUTOCONF_AS_1: &AUTOCONF_AS_1
  - 1
  AUTOCONF_AS_3: &AUTOCONF_AS_3
  - 3
  AUTOCONF_AS_4: &AUTOCONF_AS_4
  - 4
rules:
- prefixes:
  - *AUTOCONF_P_192_168_1_0_24
  origin_asns:
  - *AUTOCONF_AS_1
  neighbors:
  - *AUTOCONF_AS_3
  - *AUTOCONF_AS_4
  mitigation: manual
```
Note that withdrawals will result in prefix and rule deletion (but ASNs are preserved for future use).