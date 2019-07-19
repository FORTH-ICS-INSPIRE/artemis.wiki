**UNDER CONSTRUCTION**

### Testing Environment
Artemis comes with an integrated testing mechanism that ensures the proper function of the tool.

The testing code can be found here:
```
artemis/backend/testing/
```

### Testfiles
Inside:
```
artemis/backend/testing/testfiles/
```
you can find some testfiles that each one includes:
* packet (BGP update simulation)
* proper response
* hijack response         (if triggered)
* hijack response from db (if triggered)

These testfiles are tailored to the configuration file here:
```
artemis/backend/testing/config/config.yml
```
If you want to use customs tests you have to change both the configuration file and also create your own tests.

### Run
Run the following to start the testing procedure:
```
docker-compose -f backend/docker-compose.*.yml up --abort-on-container-exit
```
### Results

