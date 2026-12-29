# BGP Lab – Test Results

## 1. Introduction

This document records selected verification tests performed in the BGP Internet Routing Lab.

The tests cover BGP neighbor relationships, route advertisements, AS-PATH manipulation and routing information.

## 2. BGP Neighbor Verification

The following commands were used to inspect BGP neighbor relationships:

```text
show ip bgp summary
show ip bgp neighbors
```

These commands were used to examine BGP session status and neighbor information.

## 3. BGP Route Verification

The following command was used to inspect routes in the BGP table:

```text
show ip bgp
```

The BGP table was examined to identify learned prefixes, AS_PATH attributes and selected paths.

## 4. AS-PATH Prepending Test

The enterprise network advertised its route toward both ISPs.

The observed AS_PATH values for the enterprise prefix were:

| ISP | Observed AS_PATH |
|---|---|
| Vodacom (AS65002) | 65001 |
| TTCL (AS65003) | 65001 65001 65001 |

This confirms that additional AS65001 entries were included in the AS_PATH advertised toward TTCL.

## 5. Advertised Routes Verification

The following command was used to inspect routes advertised to a BGP neighbor:

```text
show ip bgp neighbors <neighbor-ip> advertised-routes
```

This helped inspect the prefixes advertised by the router to its BGP neighbor.

## 6. Test Limitations and Further Investigation

Some BGP route-selection and route-installation behaviors were observed during testing but were not fully investigated.

Further testing is required to establish the causes and verify the expected behavior in all routing scenarios.

## 7. Conclusion

The lab demonstrates the configuration and inspection of OSPF, eBGP, iBGP and BGP routing policies.

The AS-PATH prepending test also demonstrates how BGP path attributes can be manipulated to influence external route selection.
