# cverse-deployment-templates — reusability notes

**Type:** `template`

## What the consumer must change to use this elsewhere

`infra/cyberverse_config.example.yaml` contains all project-specific configuration examples that need to be replaced with actual values. `infra/nginx.www.cyberverse.cc.conf` has hardcoded domain `www.cyberverse.cc` and assumes Let's Encrypt certificate paths, which need to be updated for a new domain or certificate provider. Dockerfiles are specific to the current project's build processes and dependencies and may need adjustments for different project structures.

## Invariants you must not break

- Dockerfiles must be buildable and produce functional images.
- Docker Compose must correctly orchestrate services.
- Nginx configuration must correctly route traffic and serve static files.
