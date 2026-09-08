# Tool Plane

Tools are Model Context Protocol servers, one per data domain, and the only way an agent touches data.

| Server | Tools | What it answers |
|---|---|---|
| ais | 10 | Tracks, latest positions, gaps, MMSI conflicts, loitering, rendezvous, zone incursions, vessels near a point, open alerts |
| registry | 5 | Vessel lookup, flag history, fleet associations, the ownership network, sanctions screening (OpenSanctions or the local list) |
| geo | 5 | Zones, point in zone tests, nearest ports, reverse geocoding |
| imagery | 4 | Sentinel scene search, next pass estimate, tasking requests (create and list) |

## On AWS

The four servers run as AgentCore Runtime endpoints behind one AgentCore Gateway (`argus-tools`, IAM inbound, semantic search) with a Policy engine in enforce mode. Cedar policies and the registry records are generated from `mcp-servers/tools.json` (`make tools-inventory`): a tool added without regenerating the inventory is blocked at the gateway. Tool names through the gateway are `server___tool`; evidence is cited as `server.tool`.

A second gateway (`argus-agents`) carries the agent to agent calls. Agents resolve each other from the AWS Agent Registry before falling back to environment URLs.

## Caller identity

Every request carries a token signed through AWS STS that proves the caller's IAM role; the servers admit an allowlist of role names and nothing else. Free text from external sources passes through an untrusted content wrapper before a model sees it.

Related: [ADR-0011 gateway, policy, registry](https://github.com/techwithshadab/argus/blob/main/docs/adr/0011-agentcore-gateway-policy-registry.md), [ADR-0013 identity, discovery, harness](https://github.com/techwithshadab/argus/blob/main/docs/adr/0013-agentcore-identity-discovery-harness.md).
