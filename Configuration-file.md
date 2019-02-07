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

TBD

## 3. ASNs

TBD

## 4. Rules

TBD