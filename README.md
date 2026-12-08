# UserHub V1

**UserHub V1 is a user management web application built as a practical
learning project to understand how modern enterprise applications are
developed, containerized, deployed, and operated in the cloud.**

Version 1 covers the complete journey from local application development
to local Docker deployment and finally deployment on an Azure Virtual
Machine. The VM deployment is the final cloud deployment stage for V1.

The goal is to understand how the application, infrastructure, database,
security, networking, and deployment process work together.

------------------------------------------------------------------------

## Technology Stack

  Area                         Technologies
  ---------------------------- ------------------------
  Frontend                     React, Vite
  Backend                      Node.js, Express
  Database                     PostgreSQL
  Authentication               JWT, bcrypt
  Containerization             Docker, Docker Compose
  Web Server / Reverse Proxy   Nginx
  Infrastructure as Code       Terraform
  Cloud Platform               Microsoft Azure
  VM Initialization            cloud-init
  Secrets Management           Azure Key Vault
  Source Code Hosting          GitHub

------------------------------------------------------------------------

# Project Development and Deployment Journey

UserHub V1 was developed and deployed in three stages. Each stage
introduced additional application, containerization, infrastructure, and
cloud operations concepts.

## Stage 1 --- Local Application Development

The first stage focused on building and testing the application locally
before introducing containers or cloud infrastructure.

The application was developed using a three-tier architecture:

-   **Frontend:** React provides the user interface.
-   **Backend:** Node.js and Express handle API requests and application
    logic.
-   **Database:** PostgreSQL stores user information.

Authentication was implemented using bcrypt for password hashing and JWT
for authenticated requests.

### Implemented functionality

-   User registration
-   User login
-   Password hashing with bcrypt
-   JWT-based authentication
-   Protected profile API
-   User profile/dashboard interface
-   PostgreSQL database integration

### Local application architecture

``` mermaid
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

**What this stage taught:** frontend/backend communication, REST APIs,
database connections, authentication, environment variables, and the
separation of application responsibilities.

------------------------------------------------------------------------

## Stage 2 --- Local Docker Deployment

After confirming that the application worked locally, the next stage
focused on containerization.

Dockerfiles were created for the frontend and backend, and Docker
Compose was introduced to manage the application services together.

The frontend uses a multi-stage Docker build:

-   Node.js builds the React/Vite application.
-   Nginx serves the resulting static files.

Nginx also acts as a reverse proxy, forwarding `/api` requests to the
backend container.

PostgreSQL runs in its own container with a named Docker volume for
persistent database storage.

### Local Docker architecture

``` mermaid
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

-   Docker Compose manages the frontend, backend, and database
    containers.
-   Only Nginx exposes a port to the host.
-   Backend and database communicate over the internal Docker network.
-   PostgreSQL data persists through a named Docker volume.
-   Nginx serves the frontend build and forwards API requests to
    Express.

**What this stage taught:** Docker images, Dockerfiles, multi-stage
builds, container networking, Docker Compose, reverse proxies, service
communication, and persistent volumes.

------------------------------------------------------------------------

## Stage 3 --- Azure Virtual Machine Deployment

The final deployment stage for UserHub V1 moved the Dockerized
application from the local machine to Microsoft Azure.

Terraform was introduced to provision the Azure infrastructure, while
cloud-init automated the initial VM configuration.

### VM deployment process

1.  Terraform provisions the Azure resource group, networking, Network
    Security Group (NSG), public IP, and Ubuntu VM.
2.  Cloud-init installs Docker, Docker Compose, Git, and other required
    tools.
3.  The VM clones the UserHub repository from GitHub.
4.  Docker Compose builds the frontend and backend images using the
    Dockerfiles in the cloned repository.
5.  Docker Compose starts the frontend, backend, and PostgreSQL
    containers.
6.  Nginx makes the application accessible through the VM's public IP.

Azure Key Vault was introduced to avoid placing application secrets
directly in the deployment configuration. The VM uses its
system-assigned managed identity to retrieve the database password and
JWT secret.

### Azure VM deployment architecture

``` mermaid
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

-   Terraform provisions the VM and its supporting network resources.
-   Cloud-init automates VM initialization and application deployment.
-   Docker Compose runs the application containers on the VM.
-   Azure Key Vault stores the database password and JWT secret.
-   The VM's managed identity accesses the required Key Vault secrets.
-   Terraform state is separated so temporary VM infrastructure can be
    destroyed without destroying the persistent Key Vault.

**What this stage taught:** Azure Virtual Machines, Linux
administration, Terraform, cloud-init, managed identities, Key Vault,
NSGs, public IPs, and automated Docker deployment from a GitHub
repository.

------------------------------------------------------------------------

# Terraform Infrastructure Organization

The Terraform configurations are separated by purpose and lifecycle.

  --------------------------------------------------------------------------
  Directory                  Purpose                 Lifecycle
  -------------------------- ----------------------- -----------------------
  `terraform-VM/`            Azure VM deployment     Temporary
                             infrastructure          

  `terraform-VM/security/`   Azure Key Vault and     Persistent
                             persistent security     
                             resources               
  --------------------------------------------------------------------------

The VM infrastructure and persistent security resources use separate
Terraform states. This allows the VM environment to be destroyed after a
practice session while retaining the Key Vault.

**Important:** The Key Vault and its Terraform state must be kept
separate from temporary deployment infrastructure. Do not run
`terraform destroy` from `terraform-VM/security/` during routine
cleanup.

------------------------------------------------------------------------

# Project Structure

``` text
UserHub/
│
├── frontend/                 # React application
├── backend/                  # Node.js and Express API
├── database/                 # PostgreSQL initialization scripts
├── nginx/                    # Nginx reverse proxy configuration
├── notification-service/     # Notification service work area
│
├── terraform-VM/             # Azure VM infrastructure
│   └── security/             # Persistent Key Vault infrastructure
│
├── docs/
│   └── images/               # Project documentation and diagrams
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

------------------------------------------------------------------------

# Learning Outcomes

Through UserHub V1, the project explores:

-   Three-tier application architecture.
-   Frontend and backend integration.
-   REST API development and authentication.
-   Relational database design and connectivity.
-   Docker image creation and container orchestration.
-   Nginx reverse proxy configuration.
-   Persistent container storage.
-   Linux server administration.
-   Azure networking and virtual machines.
-   Infrastructure as Code with Terraform.
-   Cloud-init automation.
-   Azure Key Vault and managed identities.
-   Deploying an application to an Azure VM from a GitHub repository.
-   Separating temporary infrastructure from persistent security
    resources.

------------------------------------------------------------------------

# V1 Completion

UserHub V1 concludes with a working deployment model in which an Azure
Virtual Machine retrieves the application source code from GitHub,
builds the Docker images on the VM, and runs the application using
Docker Compose.

The local development and local Docker deployment stages remain part of
the project so the different deployment approaches can be compared.

**UserHub V1 establishes the application and VM deployment foundation
for the next version of the project.**
