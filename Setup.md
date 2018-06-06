### Azure Setup
#### Automated Setup

The following will show you how to setup your Azure Resources via the CLI instead of using the Portal.

First, create a solution with the following command:

`iotedgedev solution edgesolution1`

Then, cd into that solution:

`cd edgesolution`

Then, run the `iotedgedev azure` command to setup your Azure Resources. This command will bring you through a series of prompts to create Azure Resources and retrieve your IoT Hub and Edge Device connection strings and save them to the `.env` file in the root of the project. All subsequent commands will use those environment variables.

Here are all the `azure` command options:

> You can override all of these parameters with environment variables. Please see the .env file in your solution for details.

```
iotedgedev azure
    --credentials USERNAME PASSWORD
    --service-principal USERNAME PASSWORD TENANT
    --subscription THE_SUBSCRIPTION_ID 
    --resource-group-location THE_RG_LOCATION
    --resource-group-name THE_RG_NAME 
    --iothub-sku THE_IOT_SKU 
    --iothub-name THE_IOT_NAME 
    --edge-device-id THE_EDGE_DEVICE_NAME
    --update-dotenv
```

You can use the following `az cli` command to create a service principal:

```
az ad sp create-for-rbac -n "iotedgedev01"
```

> Note: Running `iotedgedev azure` without any other parameters will save you time from looking up the required parameter values. The command will help you choose the parameters in an interactive way.

Alternatively, you can deploy the IoT Hub **and** Container Registry with this **Deploy to Azure** template:

[![Azure Deployment](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fazure%2Fiotedgedev%2Fmaster%2Fassets%2Fdeploy%2FARMDeployment%2Fazuredeploy.json)

> Note: If you do not need a Container Registry, or are planning to use a local registry, then you should run the **iotedgedev azure** command instead of running this **Deploy to Azure** template, because the template includes a Container Registry.

#### Manual Setup
1. [**Create Azure IoT Hub**](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-csharp-csharp-getstarted#create-an-iot-hub)
1. **Create Edge Device** using the Azure Portal
    - In your IoT Hub, click "IoT Edge", then click "Add IoT Edge Device"

1.  **Container Registry**
    When you develop for IoT Edge, you need to host your images in a container registry, which the IoT Edge runtime will fetch the images from when it starts. 

    > By default, the IoT Edge Dev Tool, will use the Local Registry.

    We have tested the following options, but you can host your images on any Docker compatible registry host.

    1. Local Registry

        Set CONTAINER_REGISTRY_SERVER to localhost:5000 and leave CONTAINER_REGISTRY_USERNAME/CONTAINER_REGISTRY_PASSWORD blank.

        `CONTAINER_REGISTRY_SERVER="localhost:5000"`

    1. Azure Container Registry

        You can create an [**Azure Container Registry**](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal) and host your images there.
            - Make sure you enable Admin Access when you create the Azure Container Registry

        After created, open .env and set the following:

        ```
        CONTAINER_REGISTRY_SERVER="ACR URI" 
        CONTAINER_REGISTRY_USERNAME="ACR USERNAME"
        CONTAINER_REGISTRY_PASSWORD="ACR PASSWORD"
        ```

        Example:
        ```
        CONTAINER_REGISTRY_SERVER="jong.azurecr.io" 
        CONTAINER_REGISTRY_USERNAME="jong"
        CONTAINER_REGISTRY_PASSWORD="p@$$w0rd"
        ```

    1. Docker Hub

        You can also host your images on Docker Hub. Create a Docker Hub account and then open .env and enter the following:

        ```
        CONTAINER_REGISTRY_SERVER="DOCKER HUB USERNAME" 
        CONTAINER_REGISTRY_USERNAME="DOCKER HUB USERNAME"
        CONTAINER_REGISTRY_PASSWORD="DOCKER HUB PASSWORD"
        ```

        Example:

        ```
        CONTAINER_REGISTRY_SERVER="jongallant" 
        CONTAINER_REGISTRY_USERNAME="jongallant"
        CONTAINER_REGISTRY_PASSWORD="p@$$w0rd"
        ```

### Dev Machine Setup

Here's what you need to do to get Azure IoT Edge Dev Tool (aka `iotedgedev`) running on your dev machine. If you are using a separate Edge device, like a Raspberry Pi, you do not need to run all of these steps on your IoT Edge device, you can just use `iotedgectl` directly on the device. See the [IoT Edge Device Setup](#iot-edge-device-setup) section below for more information on setting up your Edge device.

> Note: See the ["Test Coverage"](#test-coverage) section below to see what the IoT Edge Dev Tool has been tested with.

#### IoT Edge Dev Container
You can use the IoT Edge Dev Tool container to avoid having to install all the dependencies on your local dev machine.  

> (Only runs on Linux Containers at this time. Windows Container support coming soon.)

1. Install **[Docker](https://docs.docker.com/engine/installation/)**

1. Run Container

    > Your iotedgedev files will be saved to the /iotedge directory on your host machine.

    **Windows**
    ```
    mkdir c:\temp\iotedge
    docker run -ti -v /var/run/docker.sock:/var/run/docker.sock -v c:/temp/iotedge:/home/iotedge microsoft/iotedgedev
    ```

    **Linux**
    ```
    sudo mkdir /home/iotedge
    docker run -ti -v /var/run/docker.sock:/var/run/docker.sock -v /home/iotedge:/home/iotedge microsoft/iotedgedev
    ``` 

1. Change to the `/iotedge` directory:

    `cd /iotedge`

1. Skip all the install steps below and jump to the [Usage](#usage) section below.

#### Local Dev Machine Setup

> You don't need to do this if you are running the container as described in the previous step.

1. Install **[Docker](https://docs.docker.com/engine/installation/)**
    - Windows    
        - Switch to Linux Containers if you are running Windows.

    - Windows Subsystem for Linux (WSL)

        > Here's a video that shows you how to setup WSL: https://www.youtube.com/watch?v=k5ZtTmHgs_8

        1. **Do not** install Docker in WSL, you can use Docker on your Windows machine by modifying the path.
        1. In Docker Settings/General, Check "Expose Daemon on tcp:// without TLS"
        1. Execute the following in a Bash terminal. This will make `docker` available in your Bash terminal.
            
            ```
            echo "PATH=\"$PATH:$HOME/bin:$HOME/.local/bin:/mnt/c/Program\ Files/Docker/Docker/resources/bin\"" >> ~/.bashrc
            echo "alias docker=docker.exe" >> ~/.bashrc
            echo "alias docker-machine=docker-machine.exe" >> ~/.bashrc
            echo "alias docker-compose=docker-compose.exe" >> ~/.bashrc
            echo "export DOCKER_HOST='tcp://localhost:2375'" >> ~/.bashrc
            source ~/.bashrc

            sudo sh -c "echo Defaults  env_keep += \"DOCKER_HOST\" >> /etc/sudoers.d/docker"
            ```
    - Linux
        - We've seen some issues with docker.io. If Edge doesn't run for you, then try installing Docker CE directly instead of via docker.io. Use the [CE install steps](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-docker-ce), or use the [convenience script](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-using-the-convenience-script).
        
1. Install **Python 2.7+ or Python 3.6+**
    - Windows - [Install from Python's website](https://www.python.org/downloads/)
    - Linux - `sudo apt install python-pip` or `sudo apt install python3-pip`
    
1. Install **[.NET Core SDK](https://www.microsoft.com/net/core#windowscmd)**
    - The .NET Core SDK does not run on ARM, so you do not need to install this on Raspberry Pi.

1. Install [Azure CLI 2.0](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)

1. Install [Azure CLI IoT Extension](https://github.com/Azure/azure-iot-cli-extension/)

    - New Install: `az extension add --name azure-cli-iot-ext`
    - Update Install: `az extension update --name azure-cli-iot-ext`

1. Install [Node.js](https://nodejs.org/en/download/)

    - Node.js is required for the `iotedgedev monitor` command, which uses the Node.js package: `iothub-explorer monitor-events`. Node.js won't be required soon as the monitor-events functionality is currently being ported to the Az IoT Extension. 

1. Install Node.js Packages

    Install the following packages: [iothub-explorer](https://www.npmjs.com/package/iothub-explorer) and [tree-kill](https://www.npmjs.com/package/tree-kill).
    
    Execute the following commands to install the packages.
    
    ```
    npm i -g iothub-explorer
    npm i -g tree-kill
    ``` 
        
1. Install **System Dependencies**

    > You can also run under a Python Virtual Environment.  See the [Python Virtual Environment Setup](#python-virtual-environment-setup) instructions below for details on how to set that up.

    1. System Dependencies
        1. Mac:
            ```
            sudo easy_install pip
            brew install libffi
            ```

        1. Raspberry Pi:
            ```
            sudo pip install --upgrade setuptools pip
            sudo apt install python2.7-dev libffi-dev libssl-dev -y
            ```
1. Install **`iotedgedev`**

    > You do not need to run this on the IoT Edge device. See the [IoT Edge Device Setup](#iot-edge-device-setup) section below for more information on setting up your IoT Edge device.

    ```
    pip install iotedgedev
    ```  