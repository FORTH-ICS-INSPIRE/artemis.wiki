# What is Grafana?
Grafana is an analytics platform that allows for querying, visualising, alerting on and understanding metrics. It comes with an increasing variety of visualisation plugins that range from graphs, to heatmaps, to tables, to maps and supports multiple datasources like InfluxDB, Prometheus, Elasticsearch, MySQL, PostgreSQL, etc. More information about the supported plugins can be found here: https://grafana.com/grafana/plugins . 
Grafana documentation is very comprehensive adn can be found here: https://grafana.com/docs/ . 
For the sake of this page we will focus on: 
- https://grafana.com/docs/administration/provisioning/
- https://grafana.com/docs/reference/templating/
- https://grafana.com/docs/features/datasources/postgres/

# Basic Grafana Terminology
* Time viewing period: It can be selected from the top right dropdown, there are presets (eg. 3 hours ago) and the user can also define a time period. One thing to note is that depending on the data source used, and the aggregation function used to consolidate data points, selecting a very big timeframe (eg. 3 years ago) can have a negative impact on specific databases under specific circumstances. 
* Time Series data: The "molecule" of an analytics platform. It's either periodic or arbitrary timestamped data in various forms (eg. key/value, documents, multi-value, etv).
* Visualisation/Graph: The representation of time-series data. Grafana can render graphs, tables, svgs, heatmaps, piecharts, bar-gauges. 
* Dashboard a collection of graphs and/or visualizations in general.

# Starting Grafana
By default Artemis docker compose does not initiate the grafana container. This can be done via the:
`docker-compose -f docker-compose.yaml -f docker-compose.grafana.yaml up -d` command. There are currently 3 options that can be configured in the docker-compose.grafana.yaml file (note that by default the last 2 are commented):
```
GF_AUTH_ANONYMOUS_ENABLED: 'true'
#GF_SECURITY_ADMIN_USER: artemis
#GF_SECURITY_ADMIN_PASSWORD: artemispass
```
GF_AUTH_ANONYMOUS_ENABLED indicates whether we would like our dashboards to be accessible in read-only mode in public. The last 2 options change the default username and password to whatever the user indicates via GF_SECURITY_ADMIN_USER and GF_SECURITY_ADMIN_PASSWORD. For more options available the reader can check: https://grafana.com/docs/installation/configuration/

Once started with default options the Grafana container spins up the grafana instance at:
`http://<your server location>:8001` . The default username/password is **admin/admin** and it is strongly suggested that it should change via the two variables mentioned above.

# Built-in dashboards
Artemis comes with 4 built-in dashboards that can be modified and extended. The dashboard links show at the home page and are also accessible via the dropdown on the top left which currently shows "Home".

## Artemis::BGP Hijacks per prefix
It includes a bar-gauge at the top that shows the number of highjacks per prefix along with the prefix and the type of the highjack. At the bottom there is a breakdown of the hijacks projected on a timeline indicating the time the hijack was detected, the number of peers that have "seen" the hijack and the type of the hijack.
At the top there is an option to filter by hijack state and by hijacked prefix.

## Artemis::BGP Updates per prefix 
It includes 3 bar-gauges showing total number of changes, announced and withdrawn prefixes. At the bottom there is a breakdown of the announcements/withdrawals projected on a timeline indicating the time the update was done
At the top there is an option to filter by prefix.

## Artemis::BGP Updates per service 
It includes 3 bar gauges that show the number of total changes, announcements and withdrawal detected by the route-servers used by Artemis.

## Artemis::Offending ASes 
It includes 2 bar gauges that show the number of hijacks detected originating from an AS number both active and inactive for the current time-viewing period. At the bottom there is a breakdown per AS projected on time depending on the time that the hijack was detected by Artemis. 

# Extending the dashboards/building your own