**UNDER CONSTRUCTION**

# Basics
We employ [rtrlib](https://github.com/rtrlib/rtrlib) and its [Python binding](https://github.com/rtrlib/python-binding) as a client in order to speak the RTR protocol with a RTR server. You can use your own server or optionally setup [routinator](https://github.com/NLnetLabs/routinator) as another ARTEMIS microservice.
In any case, you will need to specify the following `.env` variables, if you want to see the status of hijacked prefixes as seen in RPKI:
```
TBD
``` 

# Optional: setup ARTEMIS validator
We comply to the instructions in [this repository](https://github.com/NLnetLabs/routinator). Please run:
```
mkdir -p local_configs/routinator/tals
sudo chown -R 1012:1012 local_configs/routinator/tals
mkdir -p local_configs/routinator/rpki-repo
sudo chown -R 1012:1012 local_configs/routinator/rpki-repo
cp other/routinator/routinator.conf local_configs/routinator/routinator.conf
sudo chown -R 1012:1012 local_configs/routinator/routinator.conf 
```
```
sudo docker run --rm -v $(pwd)/local_configs/routinator/tals:/home/routinator/.rpki-cache/tals nlnetlabs/routinator init -f --accept-arin-rpa
```
```
docker-compose -f docker-compose.yaml ... -f docker-compose.routinator.yaml up -d
```
You are all set!