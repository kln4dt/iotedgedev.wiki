**iotedgedev**
```
Usage: iotedgedev [OPTIONS] COMMAND [ARGS]...

Options:
  --version     Show the version and exit.
  --set-config  Expands environment variables in *.template.json and copies to config folder.
  -h, --help    Show this message and exit.

Commands:
  azure     Manage Azure Resources
  build     Builds All Active Modules
  deploy    Deploys Solution to IoT Edge Device
  docker    Docker Utilities
  e2e       Push, Deploy, Start, Monitor
  init      Creates Solution and Azure Resources
  iothub    Monitor IoT Hub Events
  modules   Build and Deploy IoT Edge Modules
  monitor   Monitors Messages from IoT Edge to IoT Hub
  push      Pushes Active Modules to Container Registry
  restart   Restarts IoT Edge Runtime
  runtime   Manage IoT Edge Runtime
  solution  Manage IoT Edge Solutions
  start     Starts IoT Edge Runtime
  stop      Stops IoT Edge Runtime
```
**iotedgedev azure**
```
Usage: iotedgedev azure [OPTIONS]

  Manage Azure Resources

Options:
  --setup                         Retrieves or creates the required Azure Resources.
  --credentials <TEXT TEXT>...    Enter Azure Credentials (username password).
  --service-principal <TEXT TEXT TEXT>...
                                  Enter Azure Service Principal Credentials (username password tenant).
  --subscription TEXT             The Azure Subscription Name or Id.  [required]
  --resource-group-location [australiaeast|australiasoutheast|brazilsouth|canadacentral|canadaeast|centralindia|centralus|eastasia|eastus|eastus2|japanwest|japaneast|northeurope|northcentralus|southindia|uksouth|ukwest|westus|westeurope|southcentralus|westcentralus|westus2]
                                  The Resource Group Location.  [required]
  --resource-group-name TEXT      The Resource Group Name (Creates a new Resource Group if not found).  [required]
  --iothub-sku [F1|S1|S2|S3]      The IoT Hub SKU.  [required]
  --iothub-name TEXT              The IoT Hub Name (Creates a new IoT Hub if not found).  [required]
  --edge-device-id TEXT           The IoT Edge Device Id (Creates a new Edge Device if not found).  [required]
  --update-dotenv                 If True, the current .env will be updated with the IoT Hub and Device connection
                                  strings.  [required]
  -h, --help                      Show this message and exit.
```
**iotedgedev build**
```
Usage: iotedgedev build [OPTIONS]

  Builds All Active Modules

Options:
  --push      Pushes modules to container registry.
  --deploy    Deploys modules to Edge device using deployment.json in the config folder.
  -h, --help  Show this message and exit.
```
**iotedgedev deploy**
```
Usage: iotedgedev deploy [OPTIONS]

  Deploys Solution to IoT Edge Device

Options:
  -h, --help  Show this message and exit.
```
**iotedgedev docker**
```
Usage: iotedgedev docker [OPTIONS]

  Docker Utilities

Options:
  --setup-registry     Pulls Edge Runtime from Docker Hub and pushes to your specified container registry. Also,
                       updates config files to use CONTAINER_REGISTRY_* instead of the Microsoft Docker hub. See
                       CONTAINER_REGISTRY environment variables.
  --clean              Removes all the Docker containers and Images.
  --remove-modules     Removes only the edge modules Docker containers and images specified in ACTIVE_MODULES, not
                       edgeAgent or edgeHub.
  --remove-containers  Removes all the Docker containers
  --remove-images      Removes all the Docker images.
  --logs               Opens a new terminal window for edgeAgent, edgeHub and each edge module and saves to LOGS_PATH.
                       You can configure the terminal command with LOGS_CMD.
  --show-logs          Opens a new terminal window for edgeAgent, edgeHub and each edge module. You can configure the
                       terminal command with LOGS_CMD.
  --save-logs          Saves edgeAgent, edgeHub and each edge module logs to LOGS_PATH.
  -h, --help           Show this message and exit.
```
**iotedgedev e2e**
```
Usage: iotedgedev e2e [OPTIONS]

  Push, Deploy, Start, Monitor

Options:
  -h, --help  Show this message and exit.
```
**iotedgedev init**
```
Usage: iotedgedev init [OPTIONS]

  Creates Solution and Azure Resources

Options:
  -h, --help  Show this message and exit.
```
**iotedgedev iothub**
```
Usage: iotedgedev iothub [OPTIONS]

  Monitor IoT Hub Events

Options:
  --monitor-events  Displays events that are sent from IoT Hub device to IoT Hub.
  --timeout TEXT    Number of milliseconds to monitor for events.
  -h, --help        Show this message and exit.
```
**iotedgedev modules**
```
Usage: iotedgedev modules [OPTIONS]

  Build and Deploy IoT Edge Modules

Options:
  --build     Builds modules specified in ACTIVE_MODULES Environment Variable.
  --push      Pushes modules specified in ACTIVE_MODULES Environment Variable to container registry.
  --no-build  Informs the push command to not build modules before pushing to container registry.
  --deploy    Deploys modules to Edge device using deployment.json in the config folder.
  -h, --help  Show this message and exit.
```
**iotedgedev monitor**
```
Usage: iotedgedev monitor [OPTIONS]

  Monitors Messages from IoT Edge to IoT Hub

Options:
  --timeout TEXT  Number of milliseconds to monitor for events.
  -h, --help      Show this message and exit.
```
**iotedgedev push**
```
Usage: iotedgedev push [OPTIONS]

  Pushes Active Modules to Container Registry

Options:
  --deploy    Deploys modules to Edge device using deployment.json in the config folder.
  --no-build  Informs the push command to not build modules before pushing to container registry.
  -h, --help  Show this message and exit.
```
**iotedgedev restart**
```
Usage: iotedgedev restart [OPTIONS]

  Restarts IoT Edge Runtime

Options:
  -h, --help  Show this message and exit.
```
**iotedgedev runtime**
```
Usage: iotedgedev runtime [OPTIONS]

  Manage IoT Edge Runtime

Options:
  --setup     Setup Edge Runtime using runtime.json in config folder.
  --start     Starts Edge Runtime. Calls iotedgectl start.
  --stop      Stops Edge Runtime. Calls iotedgectl stop.
  --restart   Restarts Edge Runtime. Calls iotedgectl stop, removes module containers and images, calls iotedgectl
              setup (with --config-file) and then calls iotedgectl start.
  --status    Edge Runtime Status. Calls iotedgectl status.
  -h, --help  Show this message and exit.
```
**iotedgedev solution**
```
Usage: iotedgedev solution [OPTIONS] [NAME]

  Manage IoT Edge Solutions

Options:
  --create TEXT  Creates a new Azure IoT Edge Solution. Use `--create .` to create in current folder. Use `--create
                 TEXT` to create in a subfolder.
  -h, --help     Show this message and exit.
```
**iotedgedev start**
```
Usage: iotedgedev start [OPTIONS]

  Starts IoT Edge Runtime

Options:
  -h, --help  Show this message and exit.
```
**iotedgedev stop**
```
Usage: iotedgedev stop [OPTIONS]

  Stops IoT Edge Runtime

Options:
  -h, --help  Show this message and exit.
```

### Setup Container Registry

You can also use `iotedgedev` to host the IoT Edge runtime from your own Azure Container Registry or a Local Container Registry.  Set the `.env` values for your Container Registry and run the following command. It will pull all the IoT Edge containers from Dockerhub, tag them and upload them to the container registry you have specified in `.env`. 

> Use 'sudo' for Linux/RaspberryPi

```
iotedgedev docker --setup-registry
```


### View Docker Logs

#### Show Logs
The iotedgedev module also include a "Show Logs" command that will open a new command prompt for each module it finds in your IoT Edge config.  Just run the following command:

> Note: I haven't figured out how to launch new SSH windows in a reliable way.  It's in the backlog.  For now, you must be on the desktop of the machine to run this command.

```
iotedgedev docker --show-logs
```

You can configure the logs command in the `.env` file with the `LOGS_CMD` setting.  The `.env` file provides two options, one for [ConEmu](https://conemu.github.io/) and one for Cmd.exe.

#### Save Logs

You can also output the logs to the LOGS_PATH directory.  The following command will output all the logs and add them to an `edge-logs.zip` file that you can send to the Azure IoT support team if they request it.

```
iotedgedev docker --save-logs
```

#### Both Show and Save Logs

Run the following to show and save logs with a single command

```
iotedgedev docker --logs
```


### Local Docker Registry Setup

Instead of using a cloud based container registry, you can use a local Docker registry.  Here's how to get it setup.

1. Set `CONTAINER_REGISTRY_SERVER` in .env to `localhost:5000`. You can enter a different port if you'd like to.
1. Add `localhost:5000` and `127.0.0.1:5000` to Docker -> Settings -> Daemon -> Insecure Registries

> In the latest `iotedgedev` build, step 2 above hasn't been required. But, if you run into issues, you may want to try adding those Insecure Registries.

`iotedgedev` will look for `localhost` in your setting and take care of the rest for you.