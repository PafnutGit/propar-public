# macOS Tailscale + Squid Proxy (dev_tether_proxy)

Date: March 4, 2026

Goal:

- replace SSH reverse tunnel (`127.0.0.1:18899`) with direct Tailscale proxy path,
- keep `dev_tether_proxy` as primary provider for Booking price flow.

## 1) Configure Squid on Mac

Run from repo root on Mac:

```bash
devops/scripts/setup_mac_tailscale_proxy.sh
```

What it does:

1. installs Squid via Homebrew (`brew install squid`),
2. writes `squid.conf` with high-anonymity directives:
   - `via off`
   - `forwarded_for delete`
   - `request_header_access Via deny all`
   - `request_header_access Cache-Control deny all`
3. allows ingress only from Tailscale subnet (`100.64.0.0/10`) plus localhost.

## 2) Run Squid on Mac (no sleep)

Use the command printed by setup script, for example:

```bash
sudo caffeinate -dimsu -- squid -N -f "$(brew --prefix)/etc/squid/squid.conf"
```

## 3) Point VM runtime to Mac Tailscale IP

On VM:

```bash
export TAILSCALE_PROXY_URL=http://<MAC_TAILSCALE_IP>:3128
export BOOKING_GATEWAY_ENABLE_DEV_PROXY_PROVIDER=1
export BOOKING_PRICE_FETCH_TRANSPORT=api_gateway
```

Note:

- if `TAILSCALE_PROXY_URL` is missing, gateway falls back to legacy `http://127.0.0.1:18899` and logs warning.

## 4) Smoke checks

On VM:

```bash
curl -sS -m 20 -x "http://<MAC_TAILSCALE_IP>:3128" http://httpbin.org/ip
```

Active provider probe:

```bash
venv/bin/python devops/scripts/check_scraping_providers.py \
  --provider dev_tether_proxy --active --request-kind price --format json
```
