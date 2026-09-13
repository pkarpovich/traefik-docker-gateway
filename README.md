# Traefik Docker Gateway

This repository contains a Docker Compose setup for running a Traefik gateway. Traefik serves as a reverse proxy and
load balancer, simplifying the deployment and routing of services with automatic SSL/TLS encryption via Let's Encrypt.

## Tailscale DERP relay

`compose-derp.yml` runs a private [DERP](https://tailscale.com/kb/1118/custom-derp-servers) relay for the tailnet, deployed separately: `docker compose -f compose-derp.yml up -d --build`. It exists because both ends of the family's connections sit behind CGNAT (Netia at home, the Belarusian operators on the other side), so those connections are relayed, and Tailscale's shared Warsaw relay measured 22 Mbit/s against 780 Mbit/s direct - Plex from home buffers at that rate. A relay only forwards WireGuard packets it cannot decrypt; a private one on this droplet is bounded by the droplet's port and the home uplink instead.

Traefik terminates TLS on `derp.pkarpovich.dev` (a DNS-only Cloudflare record, the proxy would break the protocol switch) and forwards the DERP upgrade to derper on plain HTTP; derper serves TLS itself only when bound to `:443`, which Traefik owns. STUN is UDP and bypasses Traefik: `3478/udp` is published on the host. `--verify-clients` asks the host's tailscaled which nodes belong to the tailnet and admits nothing else.

The tailnet has to be told about it in the policy file (admin console, Access controls). `OmitDefaultRegions` is deliberate: nodes pick their home relay by latency, and from home Tailscale's Warsaw (8 ms) would always beat Frankfurt (25 ms), so the private relay would never be used. The cost is that with the droplet down, relayed connections have no fallback until it is back; direct connections are unaffected.

```json
"derpMap": {
  "OmitDefaultRegions": true,
  "Regions": {
    "900": {
      "RegionID": 900,
      "RegionCode": "lasso",
      "RegionName": "lasso (Frankfurt)",
      "Nodes": [{
        "Name": "lasso",
        "RegionID": 900,
        "HostName": "derp.pkarpovich.dev",
        "IPv4": "46.101.182.43",
        "DERPPort": 443,
        "STUNPort": 3478
      }]
    }
  }
}
```

Checks: `curl -si https://derp.pkarpovich.dev/derp/probe` answers 200 through Traefik; `tailscale netcheck` on any node lists region `lasso` once the policy is applied; `tailscale ping <peer>` on a relayed pair reports `via DERP(lasso)`.

## Configuration

Before starting, you need to set up your environment variables. Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
```

Required variables:

- `EMAIL`: Your email for Let's Encrypt notifications.
- `DASHBOARD_DOMAIN`: The domain for accessing the Traefik dashboard.
- `DASHBOARD_AUTH`: Basic Auth for securing the Traefik dashboard. Use htpasswd to generate credentials.
- `CF_DNS_API_TOKEN`: Cloudflare API token for DNS-01 ACME challenge (see below).

Example `.env` file:

```dotenv
EMAIL=your-email@example.com
DASHBOARD_DOMAIN=traefik.example.com
DASHBOARD_AUTH=username:$$apr1$$hjKLlZ2E$$Y8rGk7yZt2hEtyyRDT/s5/
CF_DNS_API_TOKEN=your_cloudflare_api_token
```

Note that `DASHBOARD_AUTH` should be escaped with double dollar signs.

### Cloudflare API Token Setup

This setup uses DNS-01 challenge for SSL certificates, which requires a Cloudflare API token:

1. Go to https://dash.cloudflare.com/profile/api-tokens
2. Click "Create Token"
3. Use "Edit zone DNS" template or create custom token with permissions:
   - `Zone.Zone:Read` for all zones
   - `Zone.DNS:Edit` for all zones
4. Copy the token to `CF_DNS_API_TOKEN` in your `.env` file

**Benefits of DNS-01 over HTTP-01:**
- No HTTP endpoint exposed for ACME challenges (prevents attack probes)
- Support for wildcard certificates (*.example.com)
- Works behind firewalls/NAT

## Networking

Traefik is configured to use an external network named proxy. Ensure this network is created before starting the
services:

```bash
docker network create proxy
```

## Usage

To add a service to Traefik, add the following labels to the service's Docker Compose configuration:

```yaml
labels:
    - "traefik.enable=true"
    - "traefik.http.routers.<service-name>.rule=Host(`<service-domain>`)"
    - "traefik.http.routers.<service-name>.entrypoints=web-secure"
```

Also container should be added to the proxy network

Full example:

```yaml
services:
    esport-syncer:
        build: .
        container_name: esport-syncer
        restart: unless-stopped
        expose:
            - 1984
        networks:
            - proxy
        labels:
            - "traefik.enable=true"
            - "traefik.http.routers.esport-syncer.rule=Host(`${DOMAIN}`)"
            - "traefik.http.routers.esport-syncer.entrypoints=web-secure"
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.