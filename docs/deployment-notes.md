Wazuh Deployment Notes
Environment
•	Docker Desktop
•	Windows Host
•	Wazuh Docker Deployment
Issue Encountered
Docker images referenced in docker-compose.yml:
•	wazuh-manager:5.1.0
•	wazuh-indexer:5.1.0
•	wazuh-dashboard:5.1.0
were no longer available from Docker Hub.
Lessons Learned
When deploying open-source security tooling, image versions should be validated before deployment. Older deployment packages may reference obsolete container images.
