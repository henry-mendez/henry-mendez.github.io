---
title: "BGP Traffic Engineering: Influencing Inbound Traffic Using MED"
categories:
  - Networking
tags:
  - BGP
  - Routing
  - Traffic Engineering
  - MED
---

One of the things I have been working on with BGP is how to influence inbound traffic when a customer has two redundant connections to the same service provider. Establishing two BGP sessions provides alternate paths, but what if the customer wants one link to be preferred while keeping the other available for failover?

This is where the Multi-Exit Discriminator (MED) attribute comes into play.

## The Scenario

![BGP MED topology showing redundant eBGP links between ISP AS 100 and customer AS 200]({{ '/images/BGP%20MED%20Redundant%20ISP%20Links%20Infographic.png' | relative_url }})

*Figure 1: Redundant customer-to-ISP links, with MED 100 on the primary path and MED 200 on the secondary path.*

The customer router (CUST-CE01, AS 200) establishes two eBGP sessions with ISP A (AS 100), through ISP-PE01 and ISP-PE02. The primary transit network is `198.51.100.0/31`, and the secondary transit network is `198.51.100.2/31`. Within the ISP, OSPF provides internal reachability and iBGP distributes BGP routes. The customer advertises the same prefix over both connections. The objective is to have inbound traffic traverse the primary link under normal conditions while maintaining the secondary link as a backup.

Rather than withdrawing the prefix from the secondary session, we can advertise it over both sessions with different MED values.

## What is MED?

MED is an optional, non-transitive BGP path attribute that allows an autonomous system to suggest a preferred entry point to a neighboring autonomous system.

Unlike Local Preference, where a higher value is preferred, a lower MED is preferred when MED is compared during BGP best-path selection. By default, MED is generally compared between routes received from the same neighboring AS.

## Modifying MED

On the customer router, we can apply an outbound routing policy to each eBGP neighbor to set the MED of the advertised prefix.

For illustration, consider the following values:

| Connection | Advertised prefix | MED | Intended role |
| --- | --- | --- | --- |
| Primary | 203.0.113.0/24 | 100 | Preferred |
| Secondary | 203.0.113.0/24 | 200 | Backup |

The prefix and MED values above are examples rather than production configuration details.

Both BGP sessions remain established, and both continue advertising the same prefix. Assuming higher-priority path attributes are equal and the ISP honors MED, the ISP should prefer the advertisement with a MED of 100.

It is important to distinguish the direction of the routing advertisement from the direction of the traffic. We are modifying an outbound BGP advertisement on the customer router to influence inbound traffic from the ISP. This does not directly determine which link the customer uses for outbound traffic.

## Verification and Failover

After applying the outbound routing policies, I would verify the following:

- Both eBGP sessions are established.
- The intended prefix is advertised to both neighbors.
- Each advertisement carries the intended MED.
- The ISP selects the primary path as its best route.
- The secondary route remains available as an alternate path.

To test failover in a controlled environment, the primary BGP session can be taken down. Once its route is withdrawn and BGP converges, the remaining valid path should become preferred. When the primary session is restored, the lower MED should again influence best-path selection, provided the other relevant attributes and policies remain unchanged.

## Considerations

MED is a suggestion, not a guarantee. The ISP ultimately controls its routing decisions and may ignore or overwrite the received MED. Attributes such as Local Preference and AS Path length are typically evaluated before MED.

It is also worth noting that two links connected to a single customer router provide link redundancy, but do not eliminate the customer router as a single point of failure.

## Conclusion

BGP MED is a useful tool for influencing inbound traffic when multiple connections exist between the same two autonomous systems. By advertising the same prefix with different MED values, we can establish a preferred inbound path while keeping an alternate path available for failover.

The key is to understand the direction of the policy, the order of BGP best-path selection, and how the neighboring ISP handles the MED attribute.
