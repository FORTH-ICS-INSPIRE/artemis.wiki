**UNDER CONSTRUCTION**

# Optional: setup ARTEMIS validator
We comply to the instructions in [this repository](https://github.com/NLnetLabs/routinator).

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

# Connect ARTEMIS to validator
Here we need to setup the needed .env variables for this.