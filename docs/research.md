# Research method and evidence

[Project overview](../README.md) · [Lab design](architecture.md)

## Decision rule

A capture shows what crossed an observation point. To claim an effect, the study also required a corresponding change in host state, service behavior or a system record. The thesis describes this rule in §4.1 and the defense summarizes it on slide 2. Slide numbers below follow the printed footer and exclude the title page.

1. Establish the baseline and identify the state variable relevant to the question.
2. Record ordinary traffic and the initial value or service response.
3. Introduce the experimental condition in the isolated lab.
4. Compare tcpdump and Wireshark observations with endpoint or router evidence.
5. Describe the demonstrated impact, limitations and candidate controls.

The following results come from the thesis. No new mitigation tests were run for this edition.

## 1. First-hop trust

**Chapter 5 · Defense slide 5.** Separate trials changed neighbor mappings, route selection, addresses, DNS settings and MTU. In the duplicate address detection trial, the endpoint could not configure the address. The relevant evidence depended on the mechanism. A changed next hop establishes a routing effect but does not by itself establish disclosure of application data.


## 2. Extension headers and fragmentation

**Chapter 6 · Defense slide 6.** Destination-side processing confirmed a discrepancy between what the tested filters inspected and what the receiving host accepted. The study covered both header classification and content inspection. The result applies to the tested rules.


## 3. Resource pressure

**Chapter 7 · Defense slide 7.** The router accumulated failed neighbor entries. In a separate reassembly trial, the thesis recorded 220 active contexts, 547,360 bytes in use and an increase in the Ip6ReasmReqds counter. Figure 7.2.1 shows all three starting at zero. The resource trials did not establish loss of service.


## 4. Dual-stack policy coverage

**Chapter 8 · Defense slide 8.** The same service was checked over both address families. Figures 8.1.2 and 8.1.4 establish the comparison below.

| Condition | IPv4 | IPv6 |
| --- | --- | --- |
| Baseline | Service responded | Service responded |
| IPv4 restriction applied | Request blocked | Service responded |

The IPv4 drop counter reached three packets. That count measures packets, not three independent trials. Section 8.2 separately reports that a permitted transition mechanism carried traffic when direct access was restricted.


## 5. Windows implementation case study

**Chapter 9 · Defense slide 9.** The thesis correlates a Windows stop code with a system event log entry. This supports an availability impact in the tested guest. The study does not establish arbitrary code execution or a new vulnerability discovery.


## Conclusions and limits

**Chapter 10 · Defense slide 10.** The five experiment groups point to three sources of risk. Trust in local configuration messages calls for access-layer controls. Incomplete packet inspection and inconsistent dual-stack rules call for policy validation. Implementation defects require software maintenance.

The study selected scenarios rather than sampling production networks. Some experiments temporarily changed the baseline. The Linux nodes shared a kernel and the Windows study depended on virtualization conditions. The reported counts are individual observations, not throughput benchmarks or estimates of production risk.

## Inspect the measurements

![Two snapshots of Linux reassembly state](../assets/results.svg)

The [source table](../academic/measurements.csv) records zero initial values for all three metrics in figure 7.2.1. Figure 8.1.4 shows three dropped packets totaling 180 bytes.
