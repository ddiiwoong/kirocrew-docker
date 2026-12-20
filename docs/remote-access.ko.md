# 다른 기기에서 지금 KiroCrew 세션 이어 쓰기

> 🇺🇸 **English: [remote-access.md](remote-access.md)**

이 가이드는 **Mac 에서 실행 중인 KiroCrew 의 현재 세션**을, Tailscale 이 설치되지
않은 다른 노트북에서 브라우저로 이어 쓰는 방법을 다룬다. 접속하는 쪽에는 브라우저와
허용된 Google 계정만 있으면 된다.

공개 주소는 두 가지 중에서 고를 수 있고, 둘을 함께 켜 둘 수도 있다.

| 경로 | 주소 | 필요한 것 | 쓰는 경우 |
| --- | --- | --- | --- |
| A. Tailscale Funnel | `https://<노드>.<tailnet>.ts.net` | Tailscale 계정 | 기본 경로 |
| B. Cloudflare Tunnel | `https://kirocrew.example.com` | Cloudflare 에서 관리하는 내 도메인 | 회사망처럼 `*.ts.net` 이 막힌 곳 |

두 경로 모두 앞에 **Google 로그인(OAuth2 Proxy)** 이 있고, 그 뒤에 **KiroCrew 토큰**
으로 한 번 더 인증한다. 포트포워딩이나 공인 IP 는 필요 없다.

---

## 1. 구조

```
다른 노트북 브라우저
  ├─ A: Funnel(443) ─────────────► oauth2-proxy(:4180) ──► native-bridge(:4181) ─┐
  └─ B: Cloudflare ─► cloudflared ► oauth2-proxy-custom(:4183) ► native-bridge-custom(:4182) ─┤
                                                                                    ▼
                                                   Mac 의 KiroCrew 게이트웨이 (127.0.0.1:5476)
```

- 모든 컨테이너가 `tailscale` 컨테이너의 네트워크 네임스페이스를 공유한다. 그래서
  서로 `127.0.0.1` 로 통신한다.
- 보호 대상은 **Mac 에서 실행 중인 KiroCrew** 다. 데스크톱 앱의 현재 세션이 그대로
  보인다. Docker 안의 `kirocrew` 컨테이너를 대신 공개하려면 `.env` 에
  `KIROCREW_UPSTREAM_URL=http://127.0.0.1:${KIROCREW_PORT}` 를 넣는다(경로 A 만 해당).

### native-bridge 가 필요한 이유

KiroCrew 게이트웨이는 DNS 리바인딩을 막으려고 **루프백 Host/Origin 만 받는다**.
공개 도메인으로 들어온 요청은 그대로 보내면 `403` 이 된다. 공개 origin 을 허용하려면
게이트웨이의 `dashboard.url` 을 바꾸고 재시작해야 하는데, 그러면 지금 세션이 끊긴다.

[`native-bridge.Caddyfile`](../native-bridge.Caddyfile) 은 이 문제를 다음처럼 푼다.

1. `Host` 가 공개 FQDN 이 아니면 `421` 로 거부한다.
2. `Origin` 이 비어 있지 않은데 `https://<공개 FQDN>` 과 다르면 `403` 으로 거부한다.
3. 통과한 요청만 `Host: localhost:5476`, `Origin: http://localhost:5476` 으로 바꿔
   `host.docker.internal:5476` 으로 넘긴다.

게이트웨이 설정을 바꾸거나 재시작하지 않으며, 게이트웨이 자체의 토큰 인증도 그대로
동작한다.

---

## 2. 경로 A — Tailscale Funnel

설정 절차는 [README 8절](../README.ko.md#8-외부-공개--googlegmail-로그인--funnel--oauth2-proxy)
에 있다. 요약하면 다음과 같다.

1. Google OAuth 클라이언트(웹 애플리케이션)를 만들고 리디렉션 URI 에
   `https://<노드>.<tailnet>.ts.net/oauth2/callback` 을 넣는다.
2. `.env` 에 `OAUTH2_PUBLIC_FQDN`, `OAUTH2_GOOGLE_CLIENT_ID`,
   `OAUTH2_GOOGLE_CLIENT_SECRET`, `OAUTH2_COOKIE_SECRET`(정확히 32글자)을 넣는다.
3. 허용할 Gmail 을 `authenticated_emails.txt` 에 한 줄에 하나씩 적는다.
4. `docker compose up -d && ./kirocrew.sh` 를 실행한다.

경로 A 는 Mac 쪽 KiroCrew 설정을 바꿀 필요가 없다. native-bridge 가 Host/Origin 을
처리하기 때문이다.

---

## 3. 경로 B — Cloudflare Tunnel + 내 도메인

### 3.1 도메인을 Cloudflare 로 옮기기

1. Cloudflare 대시보드 → **Add domain** 에서 도메인을 추가하고 Free 플랜을 고른다.
2. Cloudflare 가 알려 주는 네임서버 두 개(`xxx.ns.cloudflare.com`)로 등록대행사의
   네임서버를 바꾼다. 반영되는 데 몇 시간에서 하루가 걸린다.
3. Cloudflare 가 가져온 기존 레코드를 검토한다. **특히 `*` 와일드카드 레코드를 확인한다.**
   예전 DNS 의 `*.example.com → 사설 IP` 같은 레코드가 남아 있으면 새 서브도메인을
   가로챈다. 쓰지 않는 레코드는 지운다.

### 3.2 터널 만들기

1. **Networking → Tunnels → Create Tunnel** 에서 이름(예: `kirocrew`)을 정한다.
2. 환경으로 **Docker** 를 고른 뒤, 터널 개요의 **Tunnel token → Copy** 로 토큰을 복사한다.
   - 토큰은 `eyJ…` 로 시작하는 긴 문자열(약 180자)이다.
   - 36자짜리 UUID 는 **Tunnel ID** 라서 토큰으로 쓸 수 없다. 둘을 헷갈리기 쉽다.
3. **Routes → Add route → Published application** 에 다음 값을 넣는다.

| 항목 | 값 |
| --- | --- |
| Subdomain | `kirocrew` |
| Domain | `example.com` |
| Service URL | `http://127.0.0.1:4183` |

`cloudflared` 가 tailscale netns 를 공유하므로 `127.0.0.1` 이 맞다. CNAME 레코드는
Cloudflare 가 자동으로 만든다.

### 3.3 Google OAuth 리디렉션 URI 추가

경로 A 에서 쓰는 OAuth 클라이언트에 URI 를 하나 더 넣는다.

```
https://kirocrew.example.com/oauth2/callback
```

OAuth 동의 화면이 **테스트 중** 상태라면 **대상 → 테스트 사용자** 에 접속할 Gmail 을
넣어야 로그인할 수 있다.

### 3.4 `.env` 에 넣기

```bash
CUSTOM_DOMAIN_FQDN=kirocrew.example.com
CLOUDFLARE_TUNNEL_TOKEN=eyJ...        # 비밀정보, 커밋 금지
COMPOSE_PROFILES=custom-domain
```

### 3.5 기동과 확인

```bash
./kirocrew.sh
docker compose logs --tail 20 cloudflared   # "Registered tunnel connection" 이 4줄 나와야 한다
```

`custom-domain` 프로필은 `cloudflared`, `oauth2-proxy-custom`, `native-bridge-custom`
을 띄운다. 이 경로는 OAuth2 Proxy 를 따로 두기 때문에 쿠키와 리디렉션 URL 이 경로 A 와
섞이지 않는다.

---

## 4. 다른 노트북에서 접속하기

1. `https://kirocrew.example.com`(또는 `ts.net` 주소)을 연다.
2. **Sign in with Google** 을 누르고 허용된 계정으로 로그인한다.
3. KiroCrew 화면에 "세션이 만료되었습니다" 가 나오면, **Mac 의 터미널**에서 다음을 실행한다.

   ```bash
   kirocrew token
   ```

4. 출력된 링크의 `token=` **뒤의 값만** 복사해서 다음 주소로 연다. 화면의 "로그인 URL
   을 붙여넣으세요" 입력란에 이 주소를 붙여넣어도 된다.

   ```
   https://kirocrew.example.com/?token=<복사한 값>
   ```

   출력된 `http://127.0.0.1:5476/?token=...` 이나 `http://localhost:5476/?token=...`
   을 다른 노트북에서 그대로 열면 그 노트북 자신을 가리키므로 열리지 않는다. 두 줄의
   토큰 값은 같다.

5. 세션 목록에서 이어 쓸 대화를 고른다.

---

## 5. 확인 명령

```bash
# 브리지가 공개 Host/Origin 을 걸러 내는지 (200 / 403 / 421)
docker exec kirocrew-tailscale wget -S -O /dev/null \
  --header='Host: kirocrew.example.com' --header='Origin: https://kirocrew.example.com' \
  http://127.0.0.1:4182/ 2>&1 | grep HTTP/       # 200
docker exec kirocrew-tailscale wget -S -O /dev/null \
  --header='Host: kirocrew.example.com' --header='Origin: https://evil.example' \
  http://127.0.0.1:4182/ 2>&1 | grep HTTP/       # 403

# 공개 주소에 로그인 화면이 나오는지 (쿠키 없는 요청이면 403 + Sign In 페이지가 정상)
curl -sS -o /dev/null -w 'ip=%{remote_ip} code=%{http_code}\n' https://kirocrew.example.com/oauth2/sign_in
```

---

## 6. 자주 막히는 곳

| 증상 | 원인과 해결 |
| --- | --- |
| 다른 사이트 화면이나 인증서 경고가 뜬다 | **DNS 전파 지연.** 접속한 네트워크의 DNS 가 예전 응답(예: 와일드카드 → 사설 IP)을 아직 캐시하고 있다. `dig @1.1.1.1 kirocrew.example.com` 과 `dig @168.126.63.1 …` 처럼 DNS 서버마다 응답을 비교한다. 해결하려면 기다리거나, DNS 를 `1.1.1.1`/`8.8.8.8` 로 바꾸거나, 브라우저의 보안 DNS(DoH)를 켠다. 경고가 떠도 진행하지 않는다. |
| `cloudflared` 가 `Provided Tunnel token is not valid` 로 멈춘다 | Tunnel ID(36자)를 넣었다. 개요 화면의 **Tunnel token → Copy** 값을 넣는다. |
| Google `redirect_uri_mismatch` | 접속한 도메인의 `/oauth2/callback` 이 OAuth 클라이언트에 없다. |
| Google 로그인 후 `403 access_denied` | 동의 화면이 테스트 중인데 테스트 사용자에 계정이 없다. |
| Google 로그인 후 OAuth2 Proxy `403` | `authenticated_emails.txt` 에 그 계정이 없다. 고친 뒤 `docker compose up -d` 를 실행한다. |
| KiroCrew 에서 "세션이 만료되었습니다" | 정상이다. 4절의 `kirocrew token` 단계를 진행한다. |
| `502` | native-bridge 나 OAuth2 Proxy 가 죽었거나, Mac 의 KiroCrew 가 꺼져 있다. `docker compose logs native-bridge-custom oauth2-proxy-custom` 과 `kirocrew status` 로 확인한다. |
| tailscale 재시작 뒤 모든 요청이 실패한다 | 죽은 netns 를 붙들고 있다. `./kirocrew.sh` 가 tailscale 보다 먼저 시작된 컨테이너를 모두 재시작한다. |

---

## 7. 보안

- 공개 주소로 들어온 요청은 **허용된 Google 계정**과 **KiroCrew 토큰**을 모두 통과해야
  세션에 닿는다.
- native-bridge 는 Host 와 Origin 을 검사한 뒤에만 요청을 루프백으로 넘긴다. 다른
  사이트가 브라우저를 통해 대시보드를 호출하는 요청(CSRF)은 `403` 으로 막힌다.
- `KIROCREW_UPSTREAM_URL` 을 KiroCrew 포트로 바로 연결하거나, `tailscale-serve.json` 을
  OAuth2 Proxy 를 거치지 않게 바꾸면 Google 로그인 벽이 사라진다. 그렇게 바꾸지 않는다.
- `.env`(토큰·클라이언트 시크릿)와 `authenticated_emails.txt` 는 gitignore 대상이다.

---

## 8. 비용

| 구성 요소 | 비용 |
| --- | --- |
| Cloudflare DNS · Tunnel (Free 플랜) | 0원 |
| Tailscale (Personal) | 0원 |
| Google OAuth, Docker 이미지들 | 0원 |
| 도메인 | 등록대행사 연간 요금 |

---

## 9. 끄기

```bash
# 경로 B 만 끄기
docker compose --profile custom-domain stop cloudflared oauth2-proxy-custom native-bridge-custom
# .env 에서 COMPOSE_PROFILES=custom-domain 줄을 지우면 다음 기동부터 띄우지 않는다

# 경로 A 끄기
docker compose exec tailscale tailscale funnel --https=443 off
```
