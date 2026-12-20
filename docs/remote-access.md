# Continue your current KiroCrew session from another device

> 🇰🇷 **한국어: [remote-access.ko.md](remote-access.ko.md)**

This guide shows how to open **the KiroCrew session running on your Mac right now**
from another laptop's browser, without installing Tailscale on that laptop. The
other laptop needs only a browser and an allow-listed Google account.

There are two public paths. You can run either one, or both.

| Path | Address | Needs | Use when |
| --- | --- | --- | --- |
| A. Tailscale Funnel | `https://<node>.<tailnet>.ts.net` | A Tailscale account | Default |
| B. Cloudflare Tunnel | `https://kirocrew.example.com` | A domain whose DNS Cloudflare manages | A network blocks `*.ts.net` (often corporate) |

Both paths put a **Google login (OAuth2 Proxy)** in front, and the **KiroCrew token**
is a second gate behind it. No port forwarding and no public IP are needed.

---

## 1. Architecture

```
other laptop's browser
  ├─ A: Funnel(443) ─────────────► oauth2-proxy(:4180) ──► native-bridge(:4181) ─┐
  └─ B: Cloudflare ─► cloudflared ► oauth2-proxy-custom(:4183) ► native-bridge-custom(:4182) ─┤
                                                                                    ▼
                                                   KiroCrew gateway on the Mac (127.0.0.1:5476)
```

- Every container shares the `tailscale` container's network namespace, so they
  talk to each other on `127.0.0.1`.
- The protected target is **the KiroCrew running on the Mac**, so the desktop app's
  current sessions show up. To expose the Docker `kirocrew` container instead, set
  `KIROCREW_UPSTREAM_URL=http://127.0.0.1:${KIROCREW_PORT}` in `.env` (path A only).

### Why native-bridge exists

The KiroCrew gateway **accepts only loopback Host/Origin values**, as a defense
against DNS rebinding. A request that arrives on the public domain is rejected with
`403` if forwarded as-is. Trusting the public origin would mean changing the
gateway's `dashboard.url` and restarting it, which drops the current session.

[`native-bridge.Caddyfile`](../native-bridge.Caddyfile) handles this instead:

1. If `Host` is not the public FQDN, it answers `421`.
2. If `Origin` is set and is not `https://<public FQDN>`, it answers `403`.
3. Only requests that pass are rewritten to `Host: localhost:5476` and
   `Origin: http://localhost:5476`, then forwarded to `host.docker.internal:5476`.

The gateway's settings stay unchanged, nothing restarts, and the gateway's own
token check still applies.

---

## 2. Path A — Tailscale Funnel

The setup steps are in [README section 8](../README.md#8-public-access--google-gmail-login--funnel--oauth2-proxy).
In short:

1. Create a Google OAuth client (Web application) with the redirect URI
   `https://<node>.<tailnet>.ts.net/oauth2/callback`.
2. Put `OAUTH2_PUBLIC_FQDN`, `OAUTH2_GOOGLE_CLIENT_ID`, `OAUTH2_GOOGLE_CLIENT_SECRET`
   and `OAUTH2_COOKIE_SECRET` (exactly 32 characters) in `.env`.
3. List the allowed Gmail addresses in `authenticated_emails.txt`, one per line.
4. Run `docker compose up -d && ./kirocrew.sh`.

Path A needs no change to the Mac's KiroCrew settings, because native-bridge
handles Host/Origin.

---

## 3. Path B — Cloudflare Tunnel with your own domain

### 3.1 Move the domain to Cloudflare

1. In the Cloudflare dashboard, use **Add domain** and pick the Free plan.
2. At your registrar, replace the nameservers with the two Cloudflare gives you
   (`xxx.ns.cloudflare.com`). The change takes from a few hours to a day.
3. Review the records Cloudflare imported. **Check for a `*` wildcard record in
   particular.** A leftover such as `*.example.com → private IP` from the old DNS
   captures every new subdomain. Delete records you no longer use.

### 3.2 Create the tunnel

1. Go to **Networking → Tunnels → Create Tunnel** and name it (for example `kirocrew`).
2. Choose **Docker** as the environment, then copy the token from the tunnel
   overview with **Tunnel token → Copy**.
   - The token is a long string (about 180 characters) that starts with `eyJ`.
   - The 36-character UUID is the **Tunnel ID**, not the token. The two are easy to mix up.
3. Under **Routes → Add route → Published application**, enter:

| Field | Value |
| --- | --- |
| Subdomain | `kirocrew` |
| Domain | `example.com` |
| Service URL | `http://127.0.0.1:4183` |

`127.0.0.1` is correct because `cloudflared` shares the tailscale netns. Cloudflare
creates the CNAME record for you.

### 3.3 Add the Google OAuth redirect URI

Add one more URI to the OAuth client used for path A:

```
https://kirocrew.example.com/oauth2/callback
```

If the OAuth consent screen is in **Testing**, add each Gmail account that will sign
in under **Audience → Test users**.

### 3.4 Add to `.env`

```bash
CUSTOM_DOMAIN_FQDN=kirocrew.example.com
CLOUDFLARE_TUNNEL_TOKEN=eyJ...        # secret, never commit
COMPOSE_PROFILES=custom-domain
```

### 3.5 Start and check

```bash
./kirocrew.sh
docker compose logs --tail 20 cloudflared   # expect 4 "Registered tunnel connection" lines
```

The `custom-domain` profile starts `cloudflared`, `oauth2-proxy-custom` and
`native-bridge-custom`. This path has its own OAuth2 Proxy, so its cookies and
redirect URL never mix with path A.

---

## 4. Signing in from the other laptop

1. Open `https://kirocrew.example.com` (or the `ts.net` address).
2. Choose **Sign in with Google** and use an allowed account.
3. If KiroCrew shows "session expired", run this **in a terminal on the Mac**:

   ```bash
   kirocrew token
   ```

4. Copy **only the value after `token=`** from the printed link, and open this
   address. You can also paste it into the "paste a login URL" field on that screen.

   ```
   https://kirocrew.example.com/?token=<copied value>
   ```

   Do not open the printed `http://127.0.0.1:5476/?token=...` or
   `http://localhost:5476/?token=...` on the other laptop: that address points at
   the other laptop itself. Both printed lines carry the same token.

5. Pick the conversation you want to continue from the session list.

---

## 5. Check commands

```bash
# The bridge filters the public Host/Origin (200 / 403 / 421)
docker exec kirocrew-tailscale wget -S -O /dev/null \
  --header='Host: kirocrew.example.com' --header='Origin: https://kirocrew.example.com' \
  http://127.0.0.1:4182/ 2>&1 | grep HTTP/       # 200
docker exec kirocrew-tailscale wget -S -O /dev/null \
  --header='Host: kirocrew.example.com' --header='Origin: https://evil.example' \
  http://127.0.0.1:4182/ 2>&1 | grep HTTP/       # 403

# The public address shows the login page (403 + Sign In page is normal without a cookie)
curl -sS -o /dev/null -w 'ip=%{remote_ip} code=%{http_code}\n' https://kirocrew.example.com/oauth2/sign_in
```

---

## 6. Common problems

| Symptom | Cause and fix |
| --- | --- |
| A different site or a certificate warning appears | **DNS propagation lag.** The network's resolver still caches the old answer (for example wildcard → private IP). Compare answers per resolver, such as `dig @1.1.1.1 kirocrew.example.com` and `dig @168.126.63.1 …`. Wait, switch DNS to `1.1.1.1`/`8.8.8.8`, or turn on the browser's secure DNS (DoH). Do not click through the warning. |
| `cloudflared` stops with `Provided Tunnel token is not valid` | You used the Tunnel ID (36 characters). Use the value from **Tunnel token → Copy** on the overview. |
| Google `redirect_uri_mismatch` | The OAuth client is missing `/oauth2/callback` for the domain you opened. |
| `403 access_denied` after Google login | The consent screen is in Testing and the account is not a test user. |
| OAuth2 Proxy `403` after Google login | The account is not in `authenticated_emails.txt`. Fix it, then run `docker compose up -d`. |
| KiroCrew shows "session expired" | Expected. Do the `kirocrew token` step in section 4. |
| `502` | native-bridge or OAuth2 Proxy is down, or the Mac's KiroCrew is not running. Check `docker compose logs native-bridge-custom oauth2-proxy-custom` and `kirocrew status`. |
| Every request fails after tailscale restarts | Containers are holding a dead netns. `./kirocrew.sh` restarts every container that started before tailscale. |

---

## 7. Security

- A request on the public address must pass **an allow-listed Google account** and
  **the KiroCrew token** before it reaches a session.
- native-bridge forwards to loopback only after checking Host and Origin. A
  cross-site request a page makes through someone's browser (CSRF) gets `403`.
- Pointing `KIROCREW_UPSTREAM_URL` straight at the KiroCrew port, or changing
  `tailscale-serve.json` to skip OAuth2 Proxy, removes the Google login wall. Do not.
- `.env` (tokens, client secret) and `authenticated_emails.txt` are git-ignored.

---

## 8. Cost

| Component | Cost |
| --- | --- |
| Cloudflare DNS and Tunnel (Free plan) | $0 |
| Tailscale (Personal) | $0 |
| Google OAuth, the Docker images | $0 |
| Domain | Your registrar's yearly fee |

---

## 9. Turning it off

```bash
# Path B only
docker compose --profile custom-domain stop cloudflared oauth2-proxy-custom native-bridge-custom
# remove COMPOSE_PROFILES=custom-domain from .env to keep it off on the next start

# Path A
docker compose exec tailscale tailscale funnel --https=443 off
```
