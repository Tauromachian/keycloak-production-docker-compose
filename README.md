# Keycloak docker compose file

This is a simple docker-compose file to install Keycloak for production.

This repo has three compose files for different purposes:

1. `docker-compose`. Intended for standalone usage. The certificate is included directly in the volume.
2. `docker-compose.dev.yml`. Intended for development usage.
3. `docker-compose.external-cert.yml`. Intended for production behind a reverse proxy. I tried it with Nginx.

### Remember

You need to set the environment variables for this to work properly.
The .env.example contains the variables I am using. Copy it and remove the .example.
Remember to also set the KEYCLOAK_URL variable to your host's name.
