In this page, we will run the Test Scenario #1 testing the Target Site availability with a ping, query Simple data and download single data. We assume you have followed the first part of this guide and the [Test Site Preparation](Home#test-site-preparation)

We are going to run some Test Scenarios with 2 Target Sites:

* [Test Scenario TS01](Test-Scenarios-Description#ts01) on [Copernicus Open Access Hub](https://scihub.copernicus.eu/)
* [Test Scenario TS02](Test-Scenarios-Description#ts02) on [Copernicus Open Access Hub](https://scihub.copernicus.eu/)
* [Test Scenario TS05](Test-Scenarios-Description#ts05) on [Mundi Web Services](https://mundiwebservices.com)
* [Test Scenario TS13](Test-Scenarios-Description#ts13) on [Mundi Web Services](https://mundiwebservices.com)

> 💡 All Test Scenarios and their Test Cases are described in the [Test Scenarios Description](Test-Scenarios-Description) page.

The Test Scenarios are run via 2 different command line tools according to the type of Test Tcenario:

* [**Local Test Scenarios**](#Local-Test-Scenarios) are  locally executed and ran using **cdab-client** command line tool.
* [**Remote Test Scenarios**](#Remote-Test-Scenarios) are remotely executed on a virtual machines within the service providers' cloud infrastructure and ran using **cdab-remote-client** command line tool.

## Start the Test Site Container

We will start the Test Site docker container we will use for this benchmark session.

```console
docker run --detach --name testsite-1 esacdab/testsuite:latest
```

Your Test Site Container should be ready. You can control it with the following command and yoiu should have a similar output

```
$ docker ps

CONTAINER ID        IMAGE                                               COMMAND                  CREATED              STATUS              PORTS                    NAMES
0a7c0ab615fe        esacdab/testsuite:latest                            "/usr/bin/supervisor…"   About a minute ago   Up About a minute   22/tcp                   testsite-1
```

Let's now copy the `config.yaml` file [previously prepared](Home#prepare-the-test-suite-configuration-configyaml) to the container

```console
docker cp config.yaml testsite-1:config.yaml
```

## Run Query & Download Test Scenarios

In this first benchmark, we will run the 2 first Test Scenarios [TS01](Test-Scenarios-Description#ts01) and [TS02](Test-Scenarios-Description#ts02) on [Copernicus Open Access Hub](https://scihub.copernicus.eu/).

```console
docker exec -it testsite-1 cdab-client -v -tsn=testsite-1 -tn=ApiHub TS01
```

The Test will begin and wuickly you console will output something similar to

```console
2020-11-11 13:22:04,645 [1] INFO  cdabtesttools.MainClass - ===============================
2020-11-11 13:22:04,658 [1] INFO  cdabtesttools.MainClass - Validating Test Options...
2020-11-11 13:22:04,658 [1] INFO  cdabtesttools.MainClass - [1] Loading & Checking configuration
2020-11-11 13:22:04,777 [1] DEBUG cdabtesttools.MainClass - Configuration found in /config.yaml
2020-11-11 13:22:04,778 [1] INFO  cdabtesttools.MainClass - [2] Configuring target ApiHub (https://scihub.copernicus.eu/apihub)
2020-11-11 13:22:04,791 [1] DEBUG Terradue.OpenSearch.Engine.OpenSearchEngine - Scan /usr/lib/cdab-client/bin for OpenSearch plugins
2020-11-11 13:22:04,801 [1] DEBUG Terradue.OpenSearch.Engine.OpenSearchEngine - Found GeoJson [GeoJson native query] in class FeatureCollectionOpenSearchEngineExtension
2020-11-11 13:22:04,801 [1] DEBUG Terradue.OpenSearch.Engine.OpenSearchEngine - Registering extension: json
2020-11-11 13:22:04,804 [1] DEBUG Terradue.OpenSearch.Engine.OpenSearchEngine - Found Atom [Atom native query] in class AtomOpenSearchEngineExtension
2020-11-11 13:22:04,804 [1] DEBUG Terradue.OpenSearch.Engine.OpenSearchEngine - Registering extension: atom
2020-11-11 13:22:04,928 [1] DEBUG Terradue.OpenSearch.DataHub.DHuS.DataHubWrapperSettings - DHUS OpenSearch API identified
2020-11-11 13:22:04,930 [1] DEBUG cdabtesttools.Target.TargetSiteWrapper - TARGET TYPE: DATAHUB
2020-11-11 13:22:04,930 [1] INFO  cdabtesttools.MainClass - [3] Check scenarios compatibility...
2020-11-11 13:22:04,932 [1] INFO  cdabtesttools.MainClass - 1 Test Scenarios : TS01
2020-11-11 13:22:04,932 [1] INFO  cdabtesttools.MainClass - Test Options VALIDATED
2020-11-11 13:22:04,932 [1] INFO  cdabtesttools.MainClass - ===============================
2020-11-11 13:22:04,933 [1] INFO  cdabtesttools.MainClass - Setting ThreadPool Min/Max : 8/800
2020-11-11 13:22:04,948 [1] INFO  cdabtesttools.MainClass - ********************************
2020-11-11 13:22:04,948 [1] INFO  cdabtesttools.MainClass - *   EXECUTING TEST SCENARIOS   *
2020-11-11 13:22:04,948 [1] INFO  cdabtesttools.MainClass - ********************************
2020-11-11 13:22:04,949 [1] INFO  cdabtesttools.MainClass - Creating Test Cases for Test Scenario [TS01] Simple data search and single download
2020-11-11 13:22:07,672 [1] INFO  cdabtesttools.MainClass - 3 Test Case(s) for Test Scenario [TS01]
2020-11-11 13:22:07,672 [1] INFO  cdabtesttools.MainClass - Queuing Tasks for Test Case [TC101] Service Reachability
2020-11-11 13:22:07,673 [1] INFO  cdabtesttools.MainClass - Queuing Tasks for Test Case [TC201] Basic catalogue query
2020-11-11 13:22:07,673 [1] INFO  cdabtesttools.MainClass - Queuing Tasks for Test Case [TC301] Single Remote Download
2020-11-11 13:22:07,673 [Thread Pool Worker] INFO  cdabtesttools.MainClass - Tests Ignition ...
2020-11-11 13:22:07,673 [Thread Pool Worker] INFO  cdabtesttools.MainClass - 3
2020-11-11 13:22:08,673 [Thread Pool Worker] INFO  cdabtesttools.MainClass - 2
2020-11-11 13:22:09,674 [Thread Pool Worker] INFO  cdabtesttools.MainClass - 1
2020-11-11 13:22:10,674 [Thread Pool Worker] INFO  cdabtesttools.MainClass - 0
2020-11-11 13:22:11,674 [Thread Pool Worker] INFO  cdabtesttools.MainClass - Tests FIRED !!!
2020-11-11 13:22:11,675 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - Prepare TC101
2020-11-11 13:22:11,725 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - > HTTP HEAD https://scihub.copernicus.eu/apihub ...
2020-11-11 13:22:11,725 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - > HTTP HEAD https://scihub.copernicus.eu/apihub ...
2020-11-11 13:22:11,762 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - Connected to scihub.copernicus.eu
2020-11-11 13:22:11,762 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - Connected to scihub.copernicus.eu
2020-11-11 13:22:12,636 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - Reply from scihub.copernicus.eu
2020-11-11 13:22:12,638 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - SP CC 1/7
2020-11-11 13:22:12,640 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - < HTTP/1.1 200 OK 874ms
2020-11-11 13:22:13,022 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - Reply from scihub.copernicus.eu
2020-11-11 13:22:13,022 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - SP CC 1/7
2020-11-11 13:22:13,022 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - < HTTP/1.1 200 OK 1260ms
2020-11-11 13:22:13,064 [Thread Pool Worker] DEBUG cdabtesttools.Measurement.MeasurementsAnalyzer - Average Response Time : 1067ms
2020-11-11 13:22:13,065 [Thread Pool Worker] DEBUG cdabtesttools.Measurement.MeasurementsAnalyzer - Peak Response Time : 1260ms
2020-11-11 13:22:13,065 [Thread Pool Worker] DEBUG cdabtesttools.Measurement.MeasurementsAnalyzer - Error Rate : 0%
2020-11-11 13:22:13,066 [Thread Pool Worker] DEBUG cdabtesttools.Measurement.MeasurementsAnalyzer - average Concurrency : 1.68#
2020-11-11 13:22:13,066 [Thread Pool Worker] DEBUG cdabtesttools.Measurement.MeasurementsAnalyzer - peak Concurrency : 2#
2020-11-11 13:22:13,067 [Thread Pool Worker] DEBUG cdabtesttools.MainClass - Prepare TC201
2020-11-11 13:22:13,088 [Thread Pool Worker] DEBUG Terradue.OpenSearch.DataHub.DHuS.DataHubWrapperSettings - DHUS OpenSearch API identified
...
```