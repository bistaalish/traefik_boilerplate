# Traefik Boilerplate

A simple and easy-to-use boilerplate for setting up Traefik with file-based provider configuration using Docker Compose.

## Overview

This project provides a ready-to-use Traefik setup that uses the file provider for dynamic configuration. Traefik is a modern reverse proxy and load balancer that automatically manages your routing, SSL/TLS certificates, and service discovery with minimal configuration.

## Features

- **File-based Provider**: Simple YAML/TOML configuration management without database dependencies
- **Docker Compose Setup**: Quick deployment with Docker Compose
- **SSL/TLS Support**: Automatic certificate management via ACME
- **Dynamic Configuration**: Hot-reload configuration without restarting Traefik
- **Easy to Extend**: Well-organized structure for adding new services

## Project Structure

```
traefik_boilerplate/
├── acme/                    # ACME certificate storage
│   └── acme.json           # SSL certificate data (auto-generated)
├── dynamic/                # Dynamic routing configuration
│   └── routers.yml         # Route and service definitions
├── docker-compose.yml      # Docker Compose configuration
├── traefik.yml             # Traefik static configuration
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## Prerequisites

- Docker & Docker Compose installed
- A domain name (for HTTPS with Let's Encrypt)
- Basic understanding of Traefik concepts

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/bistaalish/traefik_boilerplate.git
cd traefik_boilerplate
```

### 2. Configure Environment Variables

Copy the example environment file and customize it:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```env
# Domain configuration
DOMAIN=example.com

# Email for Let's Encrypt notifications
LETSENCRYPT_EMAIL=your-email@example.com

# Traefik API credentials
TRAEFIK_USER=admin
TRAEFIK_PASSWORD=your-secure-password
```

### 3. Set ACME File Permissions

Make sure the ACME certificate file has the correct permissions:

```bash
chmod 600 acme/acme.json
```

### 4. Start Traefik

```bash
docker-compose up -d
```

### 5. Verify Installation

Access the Traefik Dashboard:

```
http://localhost:8080
```

## Configuration

### Static Configuration (traefik.yml)

The `traefik.yml` file contains Traefik's core settings:

- **Entry Points**: HTTP and HTTPS ports
- **API/Dashboard**: Web UI configuration
- **Providers**: File provider setup
- **Certificate Resolvers**: Let's Encrypt configuration
- **Logging**: Debug and access logs

### Dynamic Configuration (dynamic/routers.yml)

Define your routes and services in `dynamic/routers.yml`:

```yaml
http:
  routers:
    my-app:
      rule: "Host(`myapp.example.com`)"
      service: my-app-service
      entryPoints:
        - websecure
      tls:
        certResolver: letsencrypt

  services:
    my-app-service:
      loadBalancer:
        servers:
          - url: "http://backend:3000"
```

## Adding Services

### Method 1: Docker Services with Labels

Add Traefik labels to your Docker services in `docker-compose.yml`:

```yaml
services:
  my-app:
    image: my-app:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.my-app.rule=Host(`myapp.example.com`)"
      - "traefik.http.services.my-app.loadbalancer.server.port=3000"
```

### Method 2: File Provider Configuration

Define routes directly in `dynamic/routers.yml` for external services or complex setups.

## HTTPS/SSL Certificates

This boilerplate uses Let's Encrypt for automatic certificate management:

- Certificates are automatically requested and renewed
- Stored in `acme/acme.json` (permissions: 600)
- Supports wildcard domains with DNS challenge

To enable HTTPS on a route, add to `dynamic/routers.yml`:

```yaml
tls:
  certResolver: letsencrypt
  domains:
    - main: "example.com"
      sans:
        - "*.example.com"
```

## Useful Commands

```bash
# Start services
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f traefik

# Reload configuration (no restart needed)
docker-compose exec traefik kill -HUP 1

# Check certificate status
docker exec traefik-boilerplate cat /acme/acme.json | jq .
```

## Troubleshooting

### Certificate Issues

- Verify `acme/acme.json` has permissions `600`
- Check that your domain points to the server IP
- Ensure port 80 and 443 are accessible from the internet

### Services Not Appearing in Dashboard

- Check service labels or route configuration
- Verify service is running: `docker ps`
- Check logs: `docker-compose logs traefik`
- Ensure provider configuration is valid YAML/TOML

### Connection Refused

- Ensure backend services are running
- Verify network connectivity between Traefik and services
- Check that service URLs in configuration are correct

## Security Notes

- Change default Traefik dashboard credentials
- Use strong passwords in `.env`
- Keep your domain's DNS records private
- Regularly update Traefik and container images
- Use `.gitignore` to prevent committing sensitive data

## Documentation & Resources

- [Official Traefik Documentation](https://doc.traefik.io/)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [Let's Encrypt Documentation](https://letsencrypt.org/docs/)

## License

This project is open source and available under the MIT License.

## Support

For issues, questions, or contributions, please create an issue on the GitHub repository.

---

**Happy Routing! 🚀**