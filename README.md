# Newt for Dokploy

Docker Compose setup to run [Newt](https://github.com/fosrl/newt) — the Pangolin tunneling client — connected to your [Dokploy](https://dokploy.com) Docker network.

Attaching Newt to Dokploy's shared `dokploy-network` lets your Pangolin tunnel reach services deployed by Dokploy directly by their container/service names, with no published ports.

## Prerequisites

- A host running Dokploy (which creates the external `dokploy-network`).
- A site created in [Pangolin](https://docs.pangolin.net/manage/sites/install-site), so you have a Newt **ID**, **secret**, and **endpoint**.

## Setup

1. Copy the example env file and fill in your Pangolin credentials:

   ```bash
   cp .env.example .env
   # edit .env with your NEWT_ID, NEWT_SECRET, and PANGOLIN_ENDPOINT
   ```

2. Start Newt:

   ```bash
   docker compose up -d
   ```

3. Check the logs to confirm it registered with Pangolin:

   ```bash
   docker compose logs -f newt
   ```

## How it works

The Compose file references `dokploy-network` as an **external** network — Dokploy creates it on install, so Newt joins the same network rather than defining its own. Once connected, point your Pangolin resource targets at the Dokploy service name and internal port (e.g. `my-app:3000`). Newt tunnels the traffic without exposing any ports on the host.

```yaml
networks:
  dokploy-network:
    external: true
```

If your Dokploy network has a different name, update both references in `docker-compose.yml`. You can list networks with:

```bash
docker network ls
```

## Configuration

| Variable             | Description                                    |
| -------------------- | ---------------------------------------------- |
| `PANGOLIN_ENDPOINT`  | Your Pangolin control-plane URL                |
| `NEWT_ID`            | Newt site ID from Pangolin                     |
| `NEWT_SECRET`        | Newt site secret from Pangolin                 |

See the [Pangolin site docs](https://docs.pangolin.net/manage/sites/configure-site) for additional environment variables.

## Security note

`.env` and `newt-config.secret` are gitignored. Never commit your real Newt secret. For a more isolated approach, see Pangolin's [Compose secrets method](https://docs.pangolin.net/manage/sites/install-site).

## License

MIT — see [LICENSE](LICENSE).
