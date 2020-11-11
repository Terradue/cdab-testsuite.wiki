The Test Suite is organized around a series of [Test Scenarios](#Test-Scenarios) chaining a set of [Test Cases](#Test-Cases).

## Test Scenarios

The **Test Scenarios** are designed as a sequence of basic [Test Cases](#Test-Cases) covering one or several functionalities of the Target Site in order to reproduce a typical user operation on the target site.

The following table describes each Test Scenario vided in 2 groups:

* [**Local Test Scenarios**](#Local-Test-Scenarios) are  locally executed measuring metrics of the various functions from the local Test Site towards the Target Site. They are ran using **cdab-client** command line tool.
* [**Remote Test Scenarios**](#Remote-Test-Scenarios) are remotely executed on a virtual machines within the service providers' cloud infrastructure (when available) measuring metrics of the various functions directy within the Target Site. They are ran using **cdab-remote-client** command line tool.

### Local Test Scenarios

Scenario ID | Title                                                            | Test case sequence
------------|------------------------------------------------------------------|----------------------
<a id="ts01"></a>TS01        | Simple data search and single download                           | TC101 → TC201 → TC301
<a id="ts02"></a>TS02        | Complex data search and bulk download                            | TC101 → TC202 → TC302
<a id="ts03"></a>TS03        | Systematic periodic data search and related remote data download | TC203 → TC303
<a id="ts04"></a>TS04        | Offline data download                                            | TC204 → TC304
<a id="ts05"></a>TS05        | Data Coverage Analysis                                           | TC501 → TC502
<a id="ts06"></a>TS06        | Data Latency Analysis                                            | TC601 → TC602
<a id="ts07"></a>TS07        | Storage Upload and Download Performance                          | TC701 → TC702

### Remote Test Scenarios

| Scenario ID | Title | Test cases |
------------|------------------------------------------------------------------|----------------------
| <a id="ts11"></a>TS11 | Cloud services simple local data search and single local download on single virtual machines | TC411 (→ #TC211 → #TC311) |
| <a id="ts12"></a>TS12 | Cloud services complex local data search and multiple local download on multiple virtual machines | #TC412 (→ #TC212 → #TC312) |
| <a id="ts13"></a>TS13 | Cloud services simple local data search, download and simple processing of downloaded data | TC413 |
| <a id="ts15"></a>TS15 | Cloud services processing of specific workflows | TC415 (→ TC416) |

Test Scenario 15 (TS15) covers several end-to-end scenarios which are independent of each other.

## Test Cases

The following sections give a short overview about the simple test cases and how they can be configured and run.

### TC101: Service Reachability

### TC201: Basic query

### TC202: Complex query (geo-time filter)

### TC203: Specific query (handle multiple results pages)

### TC204: Offline data query

### TC211: Basic query from cloud services

### TC212: Complex query from cloud services

### TC301: Single remote online download

### TC302: Multiple remote online download

### TC303: Remote Bulk download

### TC304: Remote Bulk download

### TC311: Single remote online download from cloud services

### TC312: Multiple remote online download from cloud services

### TC411: Cloud Services Single Virtual Machine Provisioning

### TC412: Cloud Services Multiple Virtual Machine Provisioning

### TC413: Cloud Services Virtual Machine Provisioning for Processing

### TC415: Automated Processing of End-to-End Scenario of Specific Applications

<a id="tc501"></a>
### TC501: Catalogue Coverage

<a id="tc502"></a>
### TC502: Local Data Coverage

<a id="tc503"></a>
### TC503: Data Offer Consistency

<a id="tc601"></a>
### TC601: Data Operational Latency Analysis [Time Critical]

<a id="tc602"></a>
### TC602: Data Availability Latency Analysis

### TC701: Data Storage Upload Analysis

### TC702: Data Storage Download Analysis
