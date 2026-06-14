# Fyn - Infrastructure

The repository is used to launch all the fyn service in Docker at once.

## Launch

Before using the Fyn infrastructure, you need to setup environnement variables. You can clone the `.env.example` folder to start with bare variables :

```bash
cp .env{.example,}
```

After you've edited all the .env files, you can launch the infrastructure in developpement or in production mode:

```bash
# Developpement mode (all ports exposed)
docker compose -f compose.dev.yml up

# Production mode (only front port exposed to host)
docker compose up
```
