**UNDER CONSTRUCTION**

## BGP hijack information
* **Time Detected**:
  The time when a hijack event was first detected by the system.
* **Status**:
  TBD
* **Prefix** (IPv4/IPv6):
  TBD
* **Type**:
  See [Classification of hijacks](#classification-of-hijacks).
* **Hijacker AS**:
  TBD
* **Number of Peers Seen**:
  TBD
* **Number of ASes Infected**:
  TBD
* Additional information under "More" tab:
    * **Matched**:
      TBD
    * **Config**:
      TBD
    * **Key**:
      TBD
    * **Time Started**:
      TBD
    * **Time Ended**:
      TBD
    * **Last Update**:
      TBD
    * **Mitigation Started**:
      TBD
    * **Display Peers**:
      TBD
    * **Comment**:
      TBD
    * **Relaed BGP Updates**:
      TBD

## Classification of hijacks
In general, we classify hijack events according to the 3D taxonomy that we describe in [our paper](https://www.inspire.edu.gr/wp-content/pdfs/artemis_TON2018.pdf), as we explain in the following.

### Prefix dimension
How a hijacker manipulates a prefix. Can be:
* **Sub-prefix (S)** hijack: the attacker announces a sub-prefix of a configured super-prefix.
* **Exact-prefix (E)** hijack: the attacker announces a prefix that matches exactly a configured prefix (*note that the E dimension alone does not indicate a hijack!*).
* **sQuatting (Q)** hijack: the attacker announces a prefix that is not supposed to be seen on the public Internet control plane.

### (AS-)Path dimension
How a hijacker manipulates the path to a prefix. Can be:
* **Type-0 (0)** hijack: the attacker announces a path with an illegal origin.
* **Type-1 (0)** hijack: the attacker announces a path with a legal origin, but illegal first hop.
* **Type-N (0)** hijack: the attacker fakes a link deep in the path (N=2: the 2nd hop is illegal, N=3: the 3rd hop is illegal, etc.)
* **Type-U (0)** hijack: the attacker does not change the path at all (can be combined with a sub-prefix hijack).

### Data plane dimension
How an attacker manipulates the traffic leading to a prefix. Can be:
* **Blackholing (B)** hijack: the attacker drops packets en-route.
* **Imposture (I)** hijack: the attacker impersonates the services of a victim.
* **Man-in-the-Middle (M)** hijack: the attacker intercepts (and potentially alters) traffic en-route.

### Combinining dimensions
In general, any potential hijack can be represented as a combination of the aforementioned dimensions:
```
Prefix | Path | Data plane
```
ARTEMIS currently detects the following combinations:
* **S|0|-**: sub-prefix announced by illegal origin.
* **S|1|-**: sub-prefix announced by seemingly legal origin, but with an illegal first hop.
* **S|-|-**: not S|0|- or S|1|-, potential type-N or type-U hijack.
* **E|0|-**: exact-prefix announced by illegal origin.
* **E|1|-**: exact-prefix announced by seemingly legal origin, but with an illegal first hop.
* **Q|0|-**: squatting hijack (is always '0' on the path dimension since any origin is illegal).
* **E|-|-**: *not a hijack.*

## States
* **Ongoing**:
  TBD
* **Under mitigation**:
  TBD
* **Ignored**:
  TBD
* **Resolved**:
  TBD
* **Withdrawn**:
  TBD
* **Outdated**:
  TBD

Note that **Acknowledged** is a special (orthogonal) state denoting whether a hijack event is considered a true or false positive by the administrator.

Potential state transitions:
* TBD
* ...

## Actions
* **Mitigate**:
  TBD
* **Resove**:
  TBD
* **Ignore**:
  TBD
* **Acknowledge**:
  TBD

## Examples

### Example 1: S|0|- hijack with manual mitigation
TBD

### Example 2: False E|0|- hijack (false configuration)
TBD