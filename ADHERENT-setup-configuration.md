This wiki describes how to configure the setup used for simulations and experiments in the ADHERENT paper. It exploits [docker](https://www.docker.com/), [docker-compose](https://docs.docker.com/compose/) and an adaptation of the tools provided in the [development-iit](https://github.com/diegoferigo/development-iit) repo. Please follow the steps below to configure the setup and then follow the [ADHERENT scripts execution wiki](https://github.com/ami-iit/paper_viceconte_2021_ral_adherent/wiki/ADHERENT-scripts-execution) to actually reproduce the results in the paper.

## 1. Install [`docker`](https://www.docker.com/)

Install `docker` by following the [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) guide ([Install using the repository](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) is suggested as installation method). Make sure you follow also the post-installation steps in [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) and verify that you can run `docker` commands without `sudo` by:
```bash
docker run hello-world
```

## 2. Install [`docker-compose`](https://docs.docker.com/compose/)

Install `docker-compose` by following the [Install Docker Compose](https://docs.docker.com/compose/install/) guide and test the installation by running:
```bash
docker-compose --version
```


## 3. Pull a pre-built docker image

Pull the `adherent-docker` image (~12G) by:

```bash
docker pull ghcr.io/ami-iit/adherent-docker:latest
```

<details>
<summary>Alternative (not suggested)</summary>

If, instead, you prefer to build the image locally, clone the repo and reach the folder with dockerfiles:
```
git clone https://github.com/ami-iit/paper_viceconte_2021_ral_adherent.git adherent
cd adherent/dockerfiles
``` 
before running:
```
docker build --rm \
	--build-arg VCS_REF=`git rev-parse --short HEAD` \
	--build-arg BUILD_DATE=`date -u +"%Y-%m-%dT%H:%M:%SZ"` \
	--tag ghcr.io/ami-iit/adherent-docker \
	.
``` 

</details>

## 4. Connect the joystick

Connect the joystick to your laptop via bluetooth or usb and make sure that it can be seen as `js0` by running:
```bash
cat /dev/input/js0
```
and checking that when you press random buttons the device actually streams data (although non-ascii characters will appear on the terminal). :warning: The joystick is required to be connected when executing Step 5 below.  


<details>
<summary>Troubleshooting</summary>

If the above test fails, check first that the joystick has been successfully connected to your laptop by verifying that the device appears in the output of `dmesg`. 

Then, look for other possible identifiers of the device `js<N>` in the `/dev/inputs/` folder and repeat the check of running `cat /dev/input/js<N>` for each of them. Once you find the correct identifier, edit the `devices` field of `docker-compose.yml` file (see Section 5 below) accordingly.


</details>


## 5. Create and access the docker container

```bash
wget https://raw.githubusercontent.com/ami-iit/paper_viceconte_2021_ral_adherent/main/dockerfiles/docker-compose.yml
docker-compose up -d
docker exec -it adherent bash
```

## 6. Unzip the ADHERENT dataset

```bash
cd adherent
unzip datasets.zip
rm datasets.zip
```

## 7. Stop the docker container

Type `exit` to exit the current terminal within the docker container and then run:

```bash
docker stop adherent
```

At this stage, you will have a stopped container, ready to be reactivated to follow the [ADHERENT scripts execution wiki](https://github.com/ami-iit/paper_viceconte_2021_ral_adherent/wiki/ADHERENT-scripts-execution).

## 8. Clean the setup

:warning: This step needs to be performed only if you want to remove the setup configured as above.

Remove the docker container and then the docker image by:
```bash
docker rm adherent
docker image rm ghcr.io/ami-iit/adherent-docker:latest
```
Then [uninstall docker-compose](https://docs.docker.com/compose/install/#uninstallation) and [uninstall docker](https://docs.docker.com/compose/install/#uninstallation).


