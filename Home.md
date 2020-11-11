# Getting started ⚡️

* ▶️ [Test Site Preparation (this page)](#test-site-preparation)
* ⏬ [Run your first Test Scenario](Run-your-first-Test-Scenario)
* 
## Test Site Preparation

The Test Suite and the Test Scenarios are executed from a **Test Site** which can be any computer anywhere.

### Software requirements

For running this Test Suite properly, you only need docker installed. The getting started guide on Docker has detailed instructions for setting up Docker on [Mac](https://docs.docker.com/docker-for-mac/install), [Linux](https://docs.docker.com/install/linux/docker-ce/ubuntu) and [Windows](https://docs.docker.com/docker-for-windows/install).

Once you are done installing Docker, test your Docker installation by running the following:

```console
$ docker run hello-world

Hello from Docker.
This message shows that your installation appears to be working correctly.
...
```

### Using a Test Suite container

It is higly recommended to use the Test Suite from a container to ensure benchmark isolation as we do in this benchmark.
The Test Suite is packaged and delivered as a [Docker](https://docker.com) image ready to run Test Scenarios.

You can either

👷‍♀️ [Build and deploy your own Test Suite ](Building-Test-Suite)

or

🚢 Use the [latest release version](https://hub.docker.com/repository/docker/esacdab/testsuite) available on Docker Hub as [esacdab/testsuite:latest](https://hub.docker.com/r/esacdab/testsuite)

Pull the latest version of the image with this command

```console
$ docker pull esacdab/testsuite:latest

latest: Pulling from esacdab/testsuite
af4b0a2388c6: Already exists
c62fd00f9e96: Pulling fs layer
6689ef7e656b: Pulling fs layer
...
Digest: sha256:5b0f66149f946884af5a9993abe17ff7c2717070c6b2fd9b95091301e3016de4
Status: Downloaded newer image for esacdab/testsuite:latest
docker.io/esacdab/testsuite:latest
```

In this guide, we assume using a locally packaged Test Suite so we will refer to `esacdab/testsuite:latest` as the docker image. Please substitute with your image tag.

### Prepare the tool configuration (config.yaml)

In this Getting Started Guide, we will use the [sample configuration file](../blob/master/src/cdab-client/config.sample.yaml) that is ready to use apart from the user credentials which have to be replaced with correct ones.



> ⏭️ Next step: [Run your first Test Scenario](Run-your-first-Test-Scenario)
