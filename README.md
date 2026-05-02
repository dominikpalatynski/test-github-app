# Minimal preview repo

The simplest possible repository template for end-to-end Toolshed testing.

## Files

- `compose.yml`
- `Dockerfile`
- `index.html`

## Runtime settings in Toolshed

- `compose_file_path`: `compose.yml`
- `exposed_service_name`: `app`
- `exposed_service_port`: `8080`

## Local build

```sh
docker compose up --build
```

This template does not publish a host port because Toolshed strips `ports` when it renders the preview compose file. For Toolshed flow testing, this is the correct minimal setup.
