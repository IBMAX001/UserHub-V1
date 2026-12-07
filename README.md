# UserHub

**UserHub is a user management web application built as a practical learning project to understand how modern enterprise applications are developed, containerized, deployed, and operated in the cloud.**

The project follows an incremental approach: starting with local application development, progressing through Docker-based deployment, moving to an Azure Virtual Machine, and now exploring Azure Container Registry, Azure App Service, and CI/CD with GitHub Actions.

The goal is to understand how the application, infrastructure, database, security, networking, and deployment automation work together in a real-world cloud environment.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Authentication | JWT, bcrypt |
| Containerization | Docker, Docker Compose |
| Web Server / Reverse Proxy | Nginx |
| Infrastructure as Code | Terraform |
| Cloud Platform | Microsoft Azure |
| Container Registry | Azure Container Registry (ACR) |
| Application Hosting | Azure App Service |
| CI/CD | GitHub Actions |
| Secrets Management | Azure Key Vault |

---

# Project Development and Deployment Journey

UserHub has been developed and deployed in stages. Each stage introduced additional infrastructure and operational concepts.

## Stage 1 — Local Application Development

The first stage focused on building and testing the application locally before introducing containers or cloud infrastructure.

The application was developed using a three-tier architecture:

- **Frontend:** React provides the user interface.
- **Backend:** Node.js and Express handle API requests and application logic.
- **Database:** PostgreSQL stores user information.

Authentication was implemented using bcrypt for password hashing and JWT for authenticated requests.

### Implemented functionality

- User registration
- User login
- Password hashing with bcrypt
- JWT-based authentication
- Protected profile API
- User profile/dashboard interface
- PostgreSQL database integration

### Local application architecture

```mermaid
flowchart TB
    Browser["User Browser"]

    subgraph Local["Local Development Environment"]
        Frontend["React + Vite Frontend"]
        Backend["Node.js + Express API"]
        Database[("PostgreSQL Database")]
    end

    Browser --> Frontend
    Frontend -->|"HTTP API requests"| Backend
    Backend -->|"SQL queries"| Database
```

**What this stage taught:** frontend/backend communication, REST APIs, database connections, authentication, environment variables, and the separation of application responsibilities.

---

## Stage 2 — Local Docker Deployment

After confirming that the application worked locally, the next stage focused on containerization.

Dockerfiles were created for the frontend and backend, and Docker Compose was introduced to manage the application services together.

The frontend uses a multi-stage Docker build:
- Node.js builds the React/Vite application.
- Nginx serves the resulting static files.

Nginx also acts as a reverse proxy, forwarding `/api` requests to the backend container.

PostgreSQL runs in its own container with a named Docker volume for persistent database storage.

### Local Docker architecture

```mermaid
flowchart TB
    Browser["User Browser"]

    subgraph Docker["Docker Compose Environment"]
        Nginx["Nginx Frontend Container<br/>Serves React build<br/>Proxies /api requests"]
        Backend["Node.js + Express Container<br/>Port 5000"]
        Database[("PostgreSQL Container<br/>Port 5432")]
        Volume[("Docker Named Volume<br/>Persistent Database Data")]

        Nginx -->|"API requests"| Backend
        Backend -->|"SQL queries"| Database
        Database --- Volume
    end

    Browser -->|"HTTP :80"| Nginx
```

### Deployment characteristics

- Docker Compose manages the frontend, backend, and database containers.
- Only Nginx exposes a port to the host.
- Backend and database communicate over the internal Docker network.
- PostgreSQL data persists through a named Docker volume.
- Nginx serves the frontend build and forwards API requests to Express.

**What this stage taught:** Docker images, Dockerfiles, multi-stage builds, container networking, Docker Compose, reverse proxies, service communication, and persistent volumes.

---

## Stage 3 — Azure Virtual Machine Deployment

The next stage moved the Dockerized application from the local machine to Microsoft Azure.

Terraform was introduced to provision the Azure infrastructure, while cloud-init automated the initial VM configuration.

The VM deployment process works as follows:

1. Terraform provisions the Azure resource group, networking, NSG, public IP, and Ubuntu VM.
2. Cloud-init installs Docker, Docker Compose, Git, and other required tools.
3. The VM clones the UserHub repository from GitHub.
4. Docker Compose builds the frontend and backend images using the Dockerfiles in the cloned repository.
5. Docker Compose starts the frontend, backend, and PostgreSQL containers.
6. Nginx makes the application accessible through the VM's public IP.

Azure Key Vault was introduced to avoid placing application secrets directly in the deployment configuration. The VM uses its system-assigned managed identity to retrieve the database password and JWT secret.

### Azure VM deployment architecture

```mermaid
flowchart TB
    User["User Browser"]
    GitHub["GitHub Repository"]
    KeyVault[("Azure Key Vault<br/>Persistent Security Resource")]

    subgraph Azure["Microsoft Azure"]
        PublicIP["Azure Public IP"]
        NSG["Network Security Group"]

        subgraph VM["Ubuntu Virtual Machine"]
            CloudInit["Cloud-init<br/>Installs Docker and Git"]
            Clone["Git clone<br/>UserHub repository"]
            Build["Docker Compose build<br/>Builds images from Dockerfiles"]

            subgraph Containers["Docker Compose Containers"]
                Nginx["Nginx<br/>React frontend + API proxy"]
                Backend["Express Backend"]
                Database[("PostgreSQL")]
                Volume[("Docker Named Volume")]
            end

            CloudInit --> Clone
            Clone --> Build
            Build --> Nginx
            Build --> Backend
            Build --> Database
            Nginx -->|"API requests"| Backend
            Backend -->|"SQL queries"| Database
            Database --- Volume
        end
    end

    User --> PublicIP
    PublicIP --> NSG
    NSG --> Nginx

    VM -.->|"Managed identity retrieves secrets"| KeyVault
```

### Infrastructure and security

- Terraform provisions the VM and its supporting network resources.
- Cloud-init automates VM initialization and application deployment.
- Docker Compose runs the application containers on the VM.
- Azure Key Vault stores the database password and JWT secret.
- The VM's managed identity accesses the required Key Vault secrets.
- Terraform state is separated so temporary VM infrastructure can be destroyed without destroying the persistent Key Vault.

**What this stage taught:** Azure Virtual Machines, Linux administration, Terraform, cloud-init, managed identities, Key Vault, NSGs, public IPs, and automated Docker deployment.

---

## Stage 4 — Azure Container Registry and App Service

<em>Current project phase — implementation and deployment work in progress.</em>

The next step is moving from building containers directly on a VM to a more managed container deployment workflow.

This stage introduces Azure Container Registry (ACR), Azure App Service, and GitHub Actions.

Instead of having the VM clone the repository and build the images itself, GitHub Actions will automate the image build and publishing process.

### Target deployment workflow

1. A code change is pushed to the GitHub repository.
2. GitHub Actions runs the configured workflow.
3. The workflow builds the frontend and backend Docker images.
4. The images are pushed to Azure Container Registry.
5. Azure App Service pulls the images from ACR using managed identity.
6. The frontend and backend run as separate App Services.
7. The backend connects to Azure Database for PostgreSQL.
8. Azure Key Vault provides application secrets to the backend through managed identity.

### Target Azure architecture

```mermaid
flowchart TB
    Developer["Developer"]
    GitHub["GitHub Repository"]

    subgraph CI["CI/CD Pipeline"]
        Actions["GitHub Actions"]
        Build["Build and test Docker images"]
    end

    subgraph Azure["Microsoft Azure"]
        ACR[("Azure Container Registry<br/>Frontend and Backend Images")]

        subgraph AppService["Azure App Service"]
            Frontend["Frontend Web App<br/>React + Nginx"]
            Backend["Backend Web App<br/>Node.js + Express"]
        end

        Database[("Azure Database for PostgreSQL")]
        KeyVault[("Azure Key Vault")]
    end

    Developer --> GitHub
    GitHub -->|"Code push"| Actions
    Actions --> Build
    Build -->|"Push images"| ACR
    ACR -->|"Pull frontend image"| Frontend
    ACR -->|"Pull backend image"| Backend

    Frontend -->|"HTTPS API requests"| Backend
    Backend -->|"Database connection"| Database
    Backend -.->|"Managed identity retrieves secrets"| KeyVault
```

### Infrastructure responsibilities

| Service | Responsibility |
|---|---|
| GitHub | Source code repository |
| GitHub Actions | Automated image build and publishing workflow |
| Azure Container Registry | Stores application container images |
| Azure App Service | Hosts the frontend and backend containers |
| Azure Database for PostgreSQL | Managed application database |
| Azure Key Vault | Stores application secrets |
| Managed Identity | Enables passwordless access to supported Azure resources |
| Terraform | Provisions and manages Azure infrastructure |

### Current implementation focus

- Separating ACR and App Service infrastructure from the VM Terraform configuration.
- Creating the ACR and App Service infrastructure with Terraform.
- Building frontend and backend container images.
- Configuring GitHub Actions to build and push images to ACR.
- Configuring App Service to pull images from ACR using managed identity.
- Preparing the backend connection to Azure Database for PostgreSQL.
- Integrating Key Vault secrets with the backend App Service.

This stage is being developed separately from the existing VM deployment so that the original deployment approach remains available for comparison.

**What this stage is intended to teach:** container registries, managed application hosting, CI/CD pipelines, image versioning, managed identities, managed databases, and cloud deployment automation.

---

# Terraform Infrastructure Organization

The Terraform configurations are separated by deployment purpose and lifecycle.

| Directory | Purpose | Lifecycle |
|---|---|---|
| `terraform-VM/` | Azure VM deployment infrastructure | Temporary |
| `terraform-VM/security/` | Azure Key Vault and persistent security resources | Persistent |
| `terraform-ACR/` | ACR and App Service deployment infrastructure | Temporary |

The VM and ACR/App Service environments use separate Terraform states so they can be managed and destroyed independently.

**Important:** The Key Vault and its Terraform state are kept separate from the temporary deployment environments. The Key Vault must not be destroyed during routine practice cleanup.

---

# Project Structure

```text
UserHub/
│
├── frontend/                 # React application
├── backend/                  # Node.js and Express API
├── database/                 # PostgreSQL initialization scripts
├── nginx/                    # Nginx reverse proxy configuration
│
├── terraform-VM/             # Azure VM infrastructure
│   └── security/             # Persistent Key Vault infrastructure
│
├── terraform-ACR/            # ACR and App Service infrastructure
│
├── docs/
│   └── images/               # Project architecture diagrams
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

# Learning Outcomes

Through the development of UserHub, the project explores:

- Three-tier application architecture.
- Frontend and backend integration.
- REST API development and authentication.
- Relational database design and connectivity.
- Docker image creation and container orchestration.
- Nginx reverse proxy configuration.
- Persistent container storage.
- Linux server administration.
- Azure networking and virtual machines.
- Infrastructure as Code with Terraform.
- Cloud-init automation.
- Azure Key Vault and managed identities.
- Azure Container Registry.
- Azure App Service.
- GitHub Actions and CI/CD.
- Managed database deployment and cloud operations.

---

# Future Improvements

The project will continue to evolve as additional cloud and operational concepts are introduced.

Planned areas include:

- Completing the ACR and App Service deployment.
- Completing the GitHub Actions CI/CD workflow.
- Configuring Azure Database for PostgreSQL.
- Improving application monitoring and logging.
- Exploring deployment strategies and application availability.

---

**UserHub is a continuous learning project.** Each deployment stage builds on the previous one, making it possible to compare different ways of packaging, hosting, securing, and operating the same application.