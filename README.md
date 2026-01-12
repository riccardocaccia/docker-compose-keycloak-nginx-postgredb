# Keycloak Deployment with Nginx and PostgreSQL

This project provides a containerized Identity and Access Management (IAM) solution using **Keycloak 25**, proxied through **Nginx** for SSL termination, with **PostgreSQL** as the persistent storage.

## Architecture
- **Keycloak**: Core IAM service running on Quarkus.
- **Nginx**: Reverse proxy handling HTTPS and SSL certificates.
- **PostgreSQL**: Reliable relational database for Keycloak metadata and user data.

## Features
- **Dockerized**: Entire stack managed via Docker Compose.
- **Security**: Pre-configured Nginx template for SSL/TLS.
- **Scalability**: Decoupled database and application layers.

## Getting Started

### Prerequisites
- Docker and Docker Compose installed.
- SSL Certificates (`fullchain.pem` and `privkey.pem`) placed in `./nginx/certs/`.

### Deployment
1. Clone the repository.
2. Update the `KC_HOSTNAME` in `docker-compose.yml` with your domain.
3. Change the valuable password and name.
4. Start the stack:
   ```bash
   docker-compose up -d
