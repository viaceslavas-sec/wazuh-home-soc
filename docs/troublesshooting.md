Troubleshooting

Problem



Deployment failed with:



failed to resolve reference "wazuh/wazuh-indexer:5.1.0"

Root Cause



The docker-compose.yml file references image versions that are no longer available.

Images Found



&#x20;   wazuh-manager:5.1.0

&#x20;   wazuh-indexer:5.1.0

&#x20;   wazuh-dashboard:5.1.0



Lesson Learned

Always verify image versions before deployment.

