**UNDER CONSTRUCTION**

The ARTEMIS configuration file is written in YAML (for an ultra-fast intro to its syntax, please check [here](https://learn.getgrav.org/advanced/yaml). It is contained by default under
```
backend/configs
```
but we highly advise you to copy the default file to a new location of your choice and update the volume mapping in
[docker-compose.yaml](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L28).

The file is composed of 4 sections:

## 1. Prefixes
This section contains all declared ARTEMIS prefixes. Note that even if a prefix is declared here, it does not mean
it will be monitored by ARTEMIS; only prefixes that are involved with at least one rule (see later section)
are actually monitored and checked for hijacks. You can create prefix references by prefixing them with "&", which you can later access using the "*" prefix. You can reference both single prefixes as well as lists of prefixes. Both IPv4 and IPv6 are supported.
Example:
```
prefixes:
    # A reference for a single prefix
    simple_prefix: &my_prefix
        <IPv4|IPv6_prefix>
    # A reference for a list of prefixes
    simple_prefix_list: &my_prefixes
        - <IPv4|IPv6_prefix_1>
        - ...
        - <IPv4|IPv6_prefix_N>
```

## 2. Monitors
This sections contains all monitors that will be used to provides feeds of BGP updates to the monitoring and detection components of ARTEMIS. Currently the following feeds are supported:
* [RIPE RIS](http://stream-dev.ris.ripe.net/demo2)
  ```
  riperis: ['']
  ```
  means: "select or available RIPE RIS RRCs" (you can specify specific RRCs within the list if you like, as follows:
  ```
  riperis: [rrc19,rrc21]
  ```
* [BGPStream](https://bgpstream.caida.org/) (live) offering access to RIPE RIS and RouteViews [RRCs](https://bgpstream.caida.org/data) 
  ```
  bgpstreamlive:
      - routeviews
      - ris
  ```
  means: "select all available RRCs from RouteViews and RIPE RIS projects". You can specify one of the two or both projects.  
* [BetaBMP](https://bgpstream.caida.org/v2-beta#bmp)
  ```
  betabmp: betabmp
  ```
   means: "select all current RRCs gathering BetaBMP feed"
* [ExaBGP](https://github.com/Exa-Networks/exabgp)
  ```
  TBD
  ```
* Historical BGPStream records 
  ```
  bgpstreamhist: <csv_dir_with_formatted_BGP_updates>
  ```
  means: "replay all recorded BGP updates found in all .csv files in this directory". W.r.t. the format of the updates   
  in the files, please consult this [wiki section](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki#replaying-history).
Full example:
```
monitors:
    riperis: ['']
    bgpstreamlive:
        - routeviews
        - ris
    betabmp: betabmp
    exabgp:
        - ip: ip_to_exabgp_1
          port: port_1
        - ip: ip_to_exabgp_2
          port: port_2
    bgpstreamhist: <csv_dir_with_formatted_BGP_updates>
```

## 3. ASNs

TBD

## 4. Rules

TBD