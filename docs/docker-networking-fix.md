\# Wazuh Agent Docker Networking Fix



\## Problem



The Wazuh Linux agent disconnected after the

Wazuh Manager container changed its IP address.



Previous manager IP: 172.20.0.3



New manager IP: 172.20.0.4



\## Root Cause



The agent configuration used a Docker container IP

address that was not guaranteed to remain constant.



\## Resolution



Connected the Linux agent container to the Wazuh

Docker Compose network.



Updated the agent configuration to use:



wazuh.manager



instead of a hardcoded IP address.



\## Lessons Learned



\- Docker container IP addresses can change.

\- Docker DNS supports container-name resolution.

\- Service names provide more stable connectivity.

\- Containers must share a suitable Docker network.

