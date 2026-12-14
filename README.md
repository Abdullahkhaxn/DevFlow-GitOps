\# DevFlow GitOps



DevFlow GitOps is a deployment configuration repository for managing the DevFlow application using Docker Compose.



It includes PostgreSQL, Prometheus, Grafana and cAdvisor for container deployment and monitoring.



\## 1. Project Architecture



\- \*\*Application:\*\* DevFlow ASP.NET Core Web API

\- \*\*Database:\*\* PostgreSQL 17

\- \*\*Containerization:\*\* Docker

\- \*\*Orchestration:\*\* Docker Compose

\- \*\*Monitoring:\*\* cAdvisor

\- \*\*Metrics Collection:\*\* Prometheus

\- \*\*Monitoring Dashboard:\*\* Grafana

\- \*\*Version Control:\*\* Git and GitHub



\## 2. Repository Structure



```text

DevFlow-GitOps/

│

├── docker-compose.yml

├── .env.docker.example

├── .env.postgres.example

├── .gitignore

├── README.md

│

└── monitoring/

&#x20;   └── prometheus/

&#x20;       └── prometheus.yml

```



\## 3. Prerequisites



The following tools are required:



\- Git

\- GitHub account

\- Docker Desktop

\- Docker Compose

\- Docker Hub account



\## 4. Environment Configuration



Before deployment:



1\. Copy `.env.postgres.example` to `.env.postgres`.

2\. Copy `.env.docker.example` to `.env.docker`.

3\. Replace placeholder values with actual configuration values.

4\. Configure a strong database password and JWT key.



\*\*Security:\*\* Actual environment files containing passwords or secrets must never be committed to GitHub.



\## 5. Docker Compose Deployment



Validate the Docker Compose configuration:



```powershell

docker compose config --quiet

```



Start the services:



```powershell

docker compose up -d

```



Check running containers:



```powershell

docker compose ps

```



View container logs:



```powershell

docker compose logs

```



\## 6. Monitoring Services



The project includes the following monitoring tools:



| Service | Purpose | Local URL |

|---|---|---|

| Prometheus | Metrics collection | http://localhost:9090 |

| Grafana | Dashboards and alerts | http://localhost:3000 |

| cAdvisor | Container monitoring | http://localhost:8081 |

| DevFlow API Swagger | API testing | http://localhost:8085/swagger |



\## 7. GitOps Workflow



The deployment configuration is maintained separately from the application source code.



Workflow:



1\. Update deployment configuration.

2\. Commit changes using Git.

3\. Push changes to GitHub.

4\. Review the configuration changes.

5\. Apply approved deployment changes.

6\. Verify running containers and application availability.

7\. Restore an earlier Git version when rollback is required.



\## 8. Version Update and Rollback



To update a deployment image, modify the image tag in `docker-compose.yml`.



After reviewing the change, apply the updated configuration using Docker Compose.



For rollback, restore the previous configuration version from Git and redeploy the previously approved version.



\## 9. Security Practices



\- Keep passwords and JWT keys private.

\- Exclude actual environment files from Git.

\- Use trusted Docker images.

\- Review configuration changes before deployment.

\- Avoid committing credentials to GitHub.



\## 10. Conclusion



DevFlow GitOps provides a version-controlled deployment configuration for the DevFlow application. Docker Compose manages application and supporting services, while Prometheus, Grafana and cAdvisor provide container monitoring and alerting capabilities.


## GitOps Verification
- GitOps configuration is maintained in a separate Git repository.
- Changes are version-controlled through Git commits.
- Previous configurations can be restored using Git revert.

