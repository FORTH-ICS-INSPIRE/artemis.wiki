Welcome to the ARTEMIS wiki!

Here you will find useful instructions on how to run ARTEMIS and more.

**DISCLAIMER: While we are doing our best to keep the wiki information in sync with ARTEMIS releases,
we may occasionally miss something or show deprecated information.
Please feel free to contribute with up-to-date/complete information!**

Table of Contents
* [The basic logic of ARTEMIS](#the-basic-logic-of-artemis)
* [Configuring ARTEMIS](#configuring-artemis)  
* [Starting ARTEMIS](#starting-artemis)
* [Configuring logging and accessing ARTEMIS logs](#configuring-logging-and-accessing-artemis-logs)
* [Using the web application](#using-the-web-application)
* [Registering users](#registering-users)
* [Managing users](#managing-users)
* [User account actions (ADMIN-VIEWER)](#user-account-actions-admin-viewer)
* [Configuring and controlling ARTEMIS through the web application](#configuring-and-controlling-artemis-through-the-web-application)
* [Viewing ARTEMIS Configurations](#viewing-artemis-configurations)
* [Viewing ARTEMIS state](#viewing-artemis-state)
* [Viewing BGP Updates](#viewing-bgp-updates)
* [Viewing BGP Hijacks](#viewing-bgp-hijacks)
* [Actions on BGP hijacks](#actions-on-bgp-hijacks)
* [Invoking multiple detectors [optional]](#invoking-multiple-detectors-optional)
* [CLI controls [optional]](#cli-controls-optional)
* [Receiving BGP feed from local router/route reflector/BGP monitor via exaBGP](#receiving-bgp-feed-from-local-routerroute-reflectorbgp-monitor-via-exabgp)
* [Replaying history](#replaying-history)
* [Configuring backups](#configuring-backups)
* [Stopping and exiting ARTEMIS](#stopping-and-exiting-artemis)
* [Upgrading ARTEMIS to a new version](#upgrading-artemis-to-a-new-version)
* [Migrating an existing DB to a new version](#migrating-an-existing-db-to-a-new-version)
* [Adding new ARTEMIS tests](#adding-new-artemis-tests)
* [Screenshots](#screenshots)
* [Issues and Fixes](#issues-and-fixes)

# The basic logic of ARTEMIS
ARTEMIS receives BGP update feeds from public or private monitors in real-time (streaming feed),
cross-checks their information against a local configuration file and makes a reliable inference about
a potential hijack event within seconds, enabling immediate mitigation.

The basic philosophy behind the extensible ARTEMIS software architecture is the use of a message bus (MBUS),
used for routing messages (RPC, pub/sub, etc.) between different micro-services
within and across containers, interfacing with the MBUS between message producers and consumers.

In a nutshell, we have the following micro-services:
* Configuration
* Monitoring
* Detection
* Mitigation
* DB access/management
* Clock
* Observer
* Listener/Supervisor
* User interface

The operator (i.e., the "user") interfaces with the system by filling in a configuration file
and by interacting with the web application (UI) to control the various micro-services and
see useful information related to monitoring entries and detected hijacks (including their
current status). Configuration is imported in all micro-services since it is used for monitor
filtering, detection tuning, mitigation configuration and other functions. The feed from
the monitoring micro-service (which can stem from multiple BGP monitoring sources around the world,
including local monitors) is validated and transmitted to the detection and db access micro-services.
The detection micro-service reasons about whether what it sees is a hijack or not; if it is, it
generates a hijack entry which is in turn stored in the DB, together with the corresponding
monitoring entries. Finally, using the web application, the operator can instruct the mitigation
micro-service to mitigate a hijack or mark it as resolved/ignored. 
All information (configuration, updates, hijacks and micro-service state) is persistently
stored in the DB, which is accessed by the web application.
Clock, listener/supervisor and observer micro-services are auxiliary, and take care of periodic clock signaling, micro-service status change events and configuration change notifications, respectively. For brevity we do not elaborate more on further auxiliary micro-services. In case you are interested in more details please check the source code under backend/core or contact the ARTEMIS team.

# Configuring ARTEMIS
A comprehensive list of environment variables and their exact use can be found at [[Environment variables]],
detailing all variables used in the .env file used for ARTEMIS system configuration (non-hijack-related).

Before starting ARTEMIS, you should configure access to the web application
(used to configure/control ARTEMIS and view its state),
by editing the following file:
```
.env
```
and adjusting the following parameters/environment variables related
to the artemis_frontend:
```
ADMIN_USER=admin
ADMIN_PASS=admin123
ADMIN_EMAIL=admin@admin
```
and modifying the secrets for your own deployment (**critical**):
```
JWT_SECRET_KEY
FLASK_SECRET_KEY
SECURITY_PASSWORD_SALT
HASURA_SECRET_KEY
```
Except for the `HASURA_SECRET_KEY`, which is a master password for the graphql queries, the other
keys need to be randomly generated with the following command (generates 32 random bytes base64 string):
```
openssl rand -base64 32
```
**NOTE: For security reasons, we highly recommend randomizing these keys (no defaults), and using strong passwords.**

**Then decouple your configs from the default ones (that are under version control), by doing the following in your local artemis directory**:
```
mkdir -p local_configs && \
mkdir -p local_configs/backend && \
mkdir -p local_configs/frontend && \
cp -rn backend/configs/* local_configs/backend && \
cp -rn backend/supervisor.d local_configs/backend && \
cp -rn frontend/webapp/configs/* local_configs/frontend
```
and then change the following source mappings in docker-compose.yaml:
* [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L29) (see also comments in docker-compose.yaml file)  to:
```
- ./local_configs/backend/:/etc/artemis/
```
* [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L33) (see also comments in docker-compose.yaml file) to:
```
- ./local_configs/backend/supervisor.d/:/etc/supervisor/conf.d/
```
* [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L68) (see also comments in docker-compose.yaml file) to:
```
- ./local_configs/frontend/:/etc/artemis/
```
* [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L89) (see also comments in docker-compose.yaml file) to:
```
- ./local_configs/frontend/nginx.conf:/etc/nginx/nginx.conf
```
* [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L93) (see also comments in docker-compose.yaml file) to:
```
- ./local_configs/frontend/certs/:/etc/nginx/certs/
```
The local_configs directory is NOT under version control. The same applies to:
```
postgres-data-current
postgres-data-backup
frontend/db
```

The ARTEMIS web application supports https to ensure secure access to the application.
We use a nginx reverse proxy to terminate SSL connections before forwarding the requests
to Flask. To configure your own (e.g., self-signed) certificates, please place in the following folder:
```
local_configs/frontend/certs
```
the following files:
```
cert.pem
key.pem
```
If you want to use e.g., "let's encrypt" certificates you can do the following steps:

1. edit the file:
   ```
   other/lets_encrypt.sh
   ```
  according to your setup, and then run it with sudo (after making sure it is executable).

2. edit the nginx section of the file:
   ```
   docker-compose.yaml
   ```
   to include the following volume mappings instead of the default certs one (comment that one out):
   ```
   - /etc/letsencrypt/live/<domain>/fullchain.pem:/etc/nginx/certs/cert.pem
   - /etc/letsencrypt/live/<domain>/privkey.pem:/etc/nginx/certs/key.pem
   - /etc/letsencrypt/options-ssl-nginx.conf:/etc/nginx/options-ssl-nginx.conf
   - /etc/letsencrypt/ssl-dhparams.pem:/etc/nginx/ssl-dhparams.pem
   ```

3. edit the nginx configuration file:
   ```
   local_configs/frontend/nginx.conf
   ```
   to include the following lines:
   ```
   ssl_dhparam /etc/nginx/ssl-dhparams.pem;
   include /etc/nginx/options-ssl-nginx.conf;
   ```

Also, if you require selective access to the UI from certain IP ranges, please adjust and comment out
the nginx ACL-related lines in:
```
local_configs/frontend/nginx.conf
```
**NOTE: For security reasons, we highly recommend replacing the default certificates, as well as restricting access to the nginx server.**

You do not need to modify any other configuration files and variables for now.

Optionally, you may edit the file:
```
local_configs/frontend/webapp.cfg
```
to circumvent other default parameters used in the frontend.
These parameters and their explanation can be found at [[Additional frontend env variables]].

# Starting ARTEMIS
You can now start ARTEMIS as a multi-container application by running:
```
docker-compose up -d
```
or if you want additional services:
```
docker-compose -f docker-compose.yaml -f docker-compose.<extra_service>.yaml up -d
```
runs in detached mode (-d, to run it as a daemon; recommended mode).

Extra services that you can use with ARTEMIS are:
* exabgp: local exaBGP monitor
* migrate: for migration of already existing DBs in production deployments
* grafana: visual interfaces

*Note that while the bleeding-edge backend and frontend code is available in the repository, docker-compose is configured to pull the latest **stable** released images that are built remotely on [docker cloud](https://cloud.docker.com/). Optionally, you can run ARTEMIS with your own local code copy by uncommenting the following lines in docker-compose.yaml:*
```
# - ./backend/:/root/
# - ./frontend/:/root/
```
*and then running as described above.*

# Configuring logging and accessing ARTEMIS logs
Logging can be configured by editing the following files:
```
local_configs/frontend/logging.yaml
local_configs/backend/logging.yaml
```
Logs (which are useful for debugging) can be accessed as follows:
```
docker-compose logs
```
The "-f" flag will provide you live logs while the tool is running.
If you need the logs from a particular running container, e.g., the backend, you can also do the following:
```
docker-compose exec backend bash
cd /var/logs/artemis
```
Both containers use [Python's logging library](https://docs.python.org/3/library/logging.html) and can be configured as such. The tool supports SMTP, SMPTS and SYSLOG handlers for the loggers, which can be defined as follows:
```
smtps_handler:
    class: utils.SMTPSHandler
    level: INFO
    formatter: simple
    mailhost:
    - smtp.server.com
    - port
    fromaddr: from
    toaddrs: to
    subject: subject
    credentials:
    - username
    - password
    secure: True
```
Then, you can attach them to the already defined loggers based on their purpose. For example, backend loggers include:
* artemis_logger: Output of all services
* mail_logger: Triggered on new hijack events (targeted information to avoid spamming for mail services - **only** triggered on hijack events). For its current use, check [this line](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/backend/core/detection.py#L589).
* hijack_logger: Same as above
* taps_logger: Logger for the monitoring services

*Note that you should attach a logger you would like to use. For example, after you configure the smtps log handler in lines [32](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/backend/configs/logging.yaml#L32) - [45](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/backend/configs/logging.yaml#L45), and optionally adding your custom formatter after line [5](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/backend/configs/logging.yaml#L5), you should add the smtps_handler to the mail_logger handlers [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/backend/configs/logging.yaml#L72).*

In general, the logging.yaml files, besides auxiliary information, contain 3 sections that you can adjust according to your logging needs:
* **formatters**, which define *the format* of a log message and are used in handlers
* **handlers**, which define *how* a log message should be handled (e.g., at which level of criticality)
* **loggers**, which define *which handlers* should be used and at *which level* of criticality

For a useful tutorial on logging using yaml configurations and how to use them in Python, we refer the user to [this tutorial](https://fangpenlin.com/posts/2012/08/26/good-logging-practice-in-python/).

# Using the web application
Visually, you can now configure, control and view ARTEMIS by logging in to https://<ARTEMIS_HOST>/login.
The default ADMIN user can login with the credentials set in the .env variables.

# Registering users
```
https://<ARTEMIS_HOST>/create_account
```
Here you can input your credentials and request a new account. The new account has to be approved
by an ADMIN user. The default role for new users is VIEWER.

# Managing users
```
https://<ARTEMIS_HOST>/admin/user_management
```
Here the ADMIN user can approve pending users,
promote users to admins, demote users from admins, 
delete users and view all users.
An ADMIN can delete VIEWER users, but not ADMIN users
(these need to be demoted first; except for the root admin
user who can never be demoted and thus deleted for availability
reasons).

# User account actions (ADMIN-VIEWER)
Currently the current account-specific actions are supported:
* Password change at:
```
https://<ARTEMIS_HOST>/actions/password_change
```

# Configuring and Controlling ARTEMIS through the web application
```
https://<ARTEMIS_HOST>/admin/system
```
Here the ADMIN may switch the Monitor, Detection and Mitigation micro-services of ARTEMIS on and off,
as well as edit the configuration. The configuration file has the following (yaml) format (**please check 
[this page](https://github.com/FORTH-ICS-INSPIRE/artemis/wiki/Configuration-file) for details on the different sections**):
```
#
# ARTEMIS Configuration File
#
#
# Start of Prefix Definitions
prefixes:
  <prefix_group_1>: &prefix_group_1
    - <prefix_1>
    - <prefix_2>
    - ...
    - <prefix_N>
  ...: &...
    - ...
# End of Prefix Definitions
#
# Start of Monitor Definitions
monitors:
  riperis: ['']      
  bgpstreamlive:   
      - routeviews    
      - ris           
  betabmp: betabmp 
  # exabgp:
  #     - ip: <IP_1>
  #       port: <PORT_1>
  #     - ip: ...
  #       port: ...
  # bgpstreamhist: <path_to_csv_dir>
# End of Monitor Definitions
#
# Start of ASN Definitions
asns:
  <asn_group_1>: &asn_group_1
    - <asn_1>
    - ...
    - <asn_N>
  ...: &...
    - ...
    - ...
# End of ASN Definitions
#
# Start of Rule Definitions
rules:
- prefixes:
  - *<prefix_group_k>
  - *...
  origin_asns:
  - *<asn_group_j>
  - *...
  neighbors:
  - *<asn_group_l>
  - *...
  mitigation:
    manual
- ...
# End of Rule Definitions
```
Optionally the user can accompany the configuration with comments.

# Viewing ARTEMIS Configurations
```
https://<ARTEMIS_HOST>/main/config_comparison
```
Here the user (ADMIN|VIEWER) can view the ARTEMIS configuration history and diffs, as well as the (optional) comments attached to each configuration. Since configuration changes are atomic operations, the different configurations are keyed with their modification timestamp.

# Viewing ARTEMIS state
After being successfully logged-in to ARTEMIS, you will be redirected to the following webpage:
```
https://<ARTEMIS_HOST>/overview
```
Here you can view info about:
* your last login information (email address, time and IP address)
* the system status (status of micro-services and uptime information)
* most recent ongoing BGP hijacks related to your network's prefixes
* the ARTEMIS version you are running
* statistics about the ARTEMIS db, in particular:
  * Total number of BGP updates, as well as of unhandled (by the detection micro-service) updates
  * Total number of detected BGP hijacks (as well as a break-down in "resolved",
"under mitigation", "ongoing", "withdrawn", "outdated", "ignored" and "seen").

Please use the embedded mouse-hover info for more information on the fields.

# Viewing BGP Updates
All BGP updates captured by the monitoring system in real-time can be seen here:
```
https://<ARTEMIS_HOST>/main/bgpupdates/
```
For information on the fields, please check [[BGP update information]].
You can use the embedded mouse-hover tooltip for more information on the fields.
Regarding the BGP Updates table, the following actions are supported:
* (De)activate "Live Update" via the button at the top right of the page.
* Select past time threshold for viewing BGP updates, based on their *Timestamp* field using the controls at the top left of the page (Past 1h,..,Custom).
* Download current (filtered or not) table in json format using the *Download Table* button at the top right of the page.
* Tune the number of shown BGP update entries using the control *Show* at the top left of the page.
* Select the configured prefix that you want to filter the BGP updates against (sub-prefixes are also accounted for) using the control *Select prefix* at the top left of the page.
* Use the filters on *Prefix*, *Origin AS*, *Peer AS*, *Service* and *Type* to filter the BGP updates against, using the empty fields under the table.
* Display all distinct values for the prefixes, origins, peers and services that are present in the BGP updates.
* Get information on the current timezone based on which timestamps are displayed at the bottom right of the table.

# Viewing BGP Hijacks
All BGP hijacks detected by the detection system in real-time can be seen here:
```
https://<ARTEMIS_HOST>/main/hijacks/
```
The following fields are supported:
* Status (ongoing|under mitigation|ignored|resolved|withdrawn|outdated)
* Prefix (IPv4/IPv6)
* Type (S - Subprefix|Q - Squatting|0 - Origin|1 - fake first hop)
* Hijack AS
* Number of Peers Seen (the ones that have seen the event)
* Number of ASes Infected (the ones that seemingly route to the hijacker)
* Time Detected (timestamp of the system time queried when the hijack was detected by the detection micro-service).
* Time Ended (this is set only for resolved or withdrawn hijacks)
* Time Last Updated
* Mitigation Started (this is set for hijacks under mitigation)
* Matched Prefix (the prefix that best matched configuration, if applicable)
* Config Matched (the timestamp of the configuration against which the hijack was generated)
* Key (unique hijack key)
* Comment text

Note that after the details of a hijack, you can also see details on the BGP updates that triggered it.

Please use the embedded mouse-hover info for more information on the fields.

You can further download (filtered) hijack tables in json format, as well as display all distinct
values for the filterable fields.

# Actions on BGP hijacks
The ADMIN user can use the following buttons:
* Resolve: The hijack has finished (by successful mitigation or other actions). It marks the Time Ended
field and sets an ongoing or under mitigation hijack to resolved state. A resolve action is an implicit confirmation of the hijack event as a true positive.
* Mitigate: Start the mitigation process for this hijack. It sets the Mitigation Started field and sets an ongoing
hijack to under mitigation state. Note that the mitigation micro-service should be active for this to work.
* Ignore: the hijack is a false positive. It sets an ongoing or under mitigation hijack to ignored state.
* Acknowledge: mark the hijack as seen.

Note that only the following state transitions are enabled:
* ongoing (--> under mitigation) (--> outdated) --> resolved
* ongoing (--> under mitigation) (--> outdated) --> ignored
* ongoing (--> under mitigation) --> withdrawn (--> outdated) (--> resolved)
* ongoing (--> under mitigation) --> withdrawn (--> outdated) (--> ignored)

**NOTE: Every hijack event should eventually be either resolved or ignored by an ADMIN user.** 

The VIEWER use can see the status of a hijack but cannot activate any buttons.

More detailed information can be found at [[Hijacks, States and Actions]].

# Invoking multiple detectors [optional]
You can instruct the tool to run multiple instances of the detector micro-service in the supervisor's configuration. To do this you should modify the detection section in the configuration file that is located at `artemis/backend/supervisor.d/services.conf`. A simple example to initiate 4 detection instances:
```
[program:detection]
process_name=%(program_name)s_%(process_num)02d
numprocs=4
```
For more information on the Supervisor configuration please visit [Supervisor documentation](http://supervisord.org/).

**NOTE**: We are currently investigating scaling of other micro-services besides detection. For now please use scaling only on detectors.

# CLI controls [optional]
You can also control ARTEMIS micro-services (if required) via CLI, by executing the following command(s):
```
docker-compose exec backend bash
supervisorctl <action> <micro-service>
```
Note that micro-service = configuration|clock|database|monitor|detection|observer|listener|mitigation,
and action=start|stop|restart|status.

Also note that the web application (frontend) and the backend operate in their own separate containers; 
to e.g., restart them separately, please run the following command:
```
docker-compose restart frontend
docker-compose restart backend
```

# Receiving BGP feed from local router/route reflector/BGP monitor via exaBGP
Change the following source mapping from [here](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.exabgp.yaml#L10) to:
```
- ./local_configs/backend/exabgp.conf:/home/config/exabgp.conf
```
Edit the local_configs/backend/exabgp.conf file as follows:
```
group r1 {
    router-id <PUBLIC_IP>; # the public IP of your ARTEMIS host

    process message-logger {
        encoder json;
        receive {
            parsed;
            update;
            neighbor-changes;
        }
        run /usr/lib/python2.7.14/bin/python /home/server.py;
    }

    neighbor <NEIGHBOR_IP> { # the IP of your BGP router/etc.
        local-address <LOCAL_LAN_IP>; # the local LAN IP of your ARTEMIS host
        local-as <LOCAL_ASN>; # the local (private) exaBGP monitor ASN that you will use for peering
        peer-as <PEER_ASN>; # your ASN from which the exaBGP monitor will receive the feed
    }
}
```
Stop the current ARTEMIS instance:
```
docker-compose stop
```
Start ARTEMIS with ExaBGP enabled:
```
docker-compose -f docker-compose.yaml -f docker-compose.exabgp.yaml up -d
```
Login to the UI and configure the monitor using the web application form in
```
https://<ARTEMIS_HOST>/admin/system
```
by setting its IP address and port. An example is the following:
```
...
monitors:
  ...
  exabgp:
    - ip: exabgp # this will automatically be resolved to the exabgp container's IP
      port: 5000 # default port
...
```
**NOTE: We strongly recommend the use of eBGP instead of iBGP sessions between the
exaBGP monitor and the local router(s), in order to have information that can be better
used by the detection system.**

# Replaying history
ARTEMIS can optionally replay historical records downloaded via tools like BGPStream.
The following steps need to be done for ARTEMIS to replay these records in a streaming fashion:
* Collect the files with the BGP updates in a csv directory. Each file should have the following bgpstream-compatible format:
  ```
  <prefix>|<origin_asn>|<peer_asn>|<blank_separated_as_path>|<project>|<collector>|<update_type_A_or_W>|<bgpstream_community_json_dump>|<timestamp>
  ```
  Note that withdrawal ('W') updates do not need to have the origin asn and as path specified (these can be empty strings), while 'A' updates require all fields. The format for community json dumps is as follows:
  ```
  [
    {
      'asn': <asn>,
      'value': <value>
    },
    ...
  ]
  ```
  *For convenience, we plan to publish a bgpstream-to-csv parser/converter soon. For now you can use custom parsers to comply to the needed format. Check out the following auxiliary pseudocode for mapping bgpstream elements to csv rows.*
  ```
  if elem.type == "A":
      elem_csv_list = [
          str(elem.fields['prefix']),
          str(elem.fields['as-path'].split(" ")[-1]),
          str(elem.peer_asn),
          str(elem.fields['as-path']),
          str(rec.project),
          str(rec.collector),
          str(elem.type),
          ujson.dumps(elem.fields['communities']),
          str(elem.time),
      ]
  elif elem.type == "W":
      elem_csv_list = [
          str(elem.fields['prefix']),
          "",
          str(elem.peer_asn),
          "",
          str(rec.project),
          str(rec.collector),
          str(elem.type),
          ujson.dumps([]),
          str(rec.time),
      ]
  ```

* Stop ARTEMIS
* In docker-compose, in the backend container mappings, map the directory containing the csv files to a proper backend location, e.g.,:
  ```
  volumes:
      ... # other mappings
      - ./csv_dir/:/tmp/csv_dir/
      ... # other mappings
   ```
* Start ARTEMIS normally
* Edit ARTEMIS configuration to use the extra monitor:
  ```
  monitors:
    ... # other monitors (optional)
    bgpstreamhist: /tmp/csv_dir
  ```
* Activate monitoring and other modules if required

# Configuring backups
Before booting ARTEMIS, make sure that the other/postgres-backup.sh script
is configured with the proper DB_USER and DB_NAME (if not, please adjust accordingly).

After booting ARTEMIS, please execute the following commands:
```
docker-compose exec postgres bash
crond
exit
```
The DB will then be regularly backed up (daily) in folder postgres-data-backup.

Restoring a backed up DB: Please check [[Restoring DB from backup]].

# Stopping and exiting ARTEMIS

Note that to gracefully terminate ARTEMIS and all its services you can use the following command:
```
docker-compose -f docker-compose.yaml -f docker-compose.<extra_service>.yaml stop
```
If you want to remove the containers as well: (**warning**: whatever file/directory is not properly mapped to a persistent local file/directory will be erased after container tear-down):
```
docker-compose -f docker-compose.yaml -f docker-compose.<extra_service>.yaml down
```
In case you do not use any extra services during composition, you can simply use:
```
docker-compose stop
docker-compose down
```
respectively.

# Upgrading ARTEMIS to a new version
Before upgrading, we recommend that you ensure the following:
1. There is a recent (at most a day old) backup db.tar of the database under postgres-data-backup
2. You have copied the default configs directories under local_configs and have updated the source volume mappings
[accordingly](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/docker-compose.yaml#L28).
Then, do the following:
```
docker-compose down
# pull the latest release (if auto-merge fails, please resolve local conflicts)
git pull origin master
```
This will pull the latest master code and will correctly
set docker-compose.yaml versions.

Note that if you want to work with the bleeding edge on master you need
to comment out the lines:
```
image: inspiregroup/artemis-backend:${SYSTEM_VERSION}
image: inspiregroup/artemis-frontend:${SYSTEM_VERSION}
```
in docker-compose.yaml, and replace them with:
```
image: inspiregroup/artemis-backend:latest
image: inspiregroup/artemis-frontend:latest
```
The default SYSTEM_VERSION is set in .env.

*WARNING: If the change requires a DB upgrade (will be noted in the release), please check the next
section before doing:*
```
docker-compose up -d
```

If you want to change things at your local source code, and need to build your custom containers,
you can use the following lines instead (for backend and frontend containers, respectively):
```
build: ./backend
build: ./frontend
```
Custom building can be triggered with:
```
docker-compose build
```

# Migrating an existing DB to a new version
While developing ARTEMIS, we may also need to change the DB schema.
In general, we aim to always remain backwards compatible; however
you will probably be not able to run new code on an old schema.
For this reason, we have developed an automated migration process that takes
care of such migrations. 
To migrate to a new DB state that is in sync with the current code, simply execute the 
ARTEMIS version upgrade workflow.
If everything rolled down correctly (according to the logs), you will see that the migration process was successful
and ARTEMIS will be able to start correctly with "up -d".
If something fails, please contact the ARTEMIS team.

# Adding new ARTEMIS tests
The following [file](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/backend/testing/messages.json) needs to be updated. Details to follow.

# Screenshots
Please check [[UI-how-to-and-screenshots]].

# Issues and Fixes
* IPv4 DNS resolvers

For the RIPE RIS monitors to work, you need to have an IPv4 DNS resolver on the machine that runs the backend docker container.

* Browser support and compatibility

Some older version of browsers do not use session cookies by default on the Fetch API. This means that communication with GraphQL will not work and you will have parseJSON syntax error on the console of the browser. 

To fix this, either update your browser or download the newest version of the tool.