# Migration Plan: nginx to Caddy

## Executive Summary

This document outlines the complete migration plan for replacing nginx with Caddy in the remnawave-reverse-proxy project. The migration will leverage Caddy's built-in ACME support for automatic HTTPS, significantly simplifying the architecture by eliminating external certbot dependencies.

---

## Current Architecture Analysis

### Components Using nginx

| Component | Purpose | nginx Features Used |
|-----------|---------|---------------------|
| remnawave-nginx container | Reverse proxy | SSL termination, upstream proxy, cookie auth |
| Panel installation | HTTPS access | Standard HTTPS on port 443 |
| Node installation | Xray fallback | Unix socket with proxy_protocol |
| Panel+Node installation | Combined | Unix socket with proxy_protocol |

### Current Traffic Flow

```
Panel Only:
  Client → Port 443 (Caddy/nginx) → Backend Services

Panel + Node / Node Only:
  Client → Port 443 (Xray REALITY) → Unix Socket → nginx → Backend Services
                                                         → Static Files (selfsteal)
```

### External Dependencies to Remove

1. `certbot` package
2. `python3-certbot-dns-cloudflare` package
3. `/etc/letsencrypt/` directory management
4. Cron jobs for certificate renewal
5. `~/.secrets/certbot/cloudflare.ini` credentials file

---

## Caddy Architecture

### Key Advantages

1. **Automatic HTTPS**: Built-in ACME client with automatic certificate management
2. **Simpler Configuration**: Caddyfile syntax is more readable than nginx.conf
3. **HTTP/3 Support**: Native QUIC/HTTP3 support
4. **Automatic Renewals**: No cron jobs needed
5. **On-demand TLS**: Certificates obtained as needed

### Technical Considerations

#### Unix Socket with Proxy Protocol

Caddy supports Unix sockets and proxy protocol through:
- `bind unix//path/to/socket` directive
- `listener_wrappers` with `proxy_protocol` module

**Note**: The standard Caddy Docker image does not include proxy_protocol support. We need to use a custom build or the `caddy-docker-proxy` variant with modules.

#### Cookie-based Authentication

Caddy can implement cookie-based auth using:
- `header_regexp` matcher for cookies
- `uri` matcher for query parameters
- `respond` directive for unauthorized access

---

## Migration Tasks

### 1. Docker Image Selection

**Option A: Use caddy-builder with custom modules** (Recommended)
```dockerfile
FROM caddy:2-builder AS builder
RUN xcaddy build \
    --with github.com/mastercactapus/caddy2-proxyprotocol

FROM caddy:2
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

**Option B: Use standard Caddy image**
- Works for panel-only installations
- Requires alternative approach for Xray integration

**Recommendation**: Create a custom Caddy image with proxy_protocol support to maintain full compatibility.

### 2. Caddyfile Templates

#### 2.1 Panel + Node Installation (with Xray)

```caddyfile
{
    admin off
    auto_https disable_redirects
    servers :443 {
        listener_wrappers {
            proxy_protocol {
                timeout 5s
                allow 127.0.0.1/8
            }
        }
    }
}

# Panel Domain
{$PANEL_DOMAIN} {
    bind unix//dev/shm/caddy.sock

    @auth_cookie header_regexp Cookie (?i){$COOKIE_NAME}={$COOKIE_VALUE}
    @auth_query query {$COOKIE_NAME}={$COOKIE_VALUE}
    @authorized expression {header.Cookie}.contains("{$COOKIE_NAME}={$COOKIE_VALUE}") || {query.{$COOKIE_NAME}} == "{$COOKIE_VALUE}"

    header Set-Cookie "{$COOKIE_NAME}={$COOKIE_VALUE}; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000" {
        defer
    }

    @unauthorized not @authorized
    handle @unauthorized {
        root * /var/www/html
        file_server
    }

    handle @authorized {
        reverse_proxy http://127.0.0.1:3000 {
            header_up Host {host}
            header_up X-Real-IP {remote_host}
            header_up X-Forwarded-For {remote_host}
            header_up X-Forwarded-Proto {scheme}
        }
    }
}

# Subscription Domain
{$SUB_DOMAIN} {
    bind unix//dev/shm/caddy.sock

    reverse_proxy http://127.0.0.1:3010 {
        header_up Host {host}
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }

    handle_errors {
        respond 404
    }
}

# Selfsteal Domain
{$SELFSTEAL_DOMAIN} {
    bind unix//dev/shm/caddy.sock

    root * /var/www/html
    file_server

    header X-Robots-Tag "noindex, nofollow, noarchive, nosnippet, noimageindex"
}

# Catch-all for unknown hosts
:443 {
    bind unix//dev/shm/caddy.sock
    respond 444
}
```

#### 2.2 Panel Only Installation (Standard HTTPS)

```caddyfile
{
    admin off
    email {$ACME_EMAIL}
}

# Panel Domain
{$PANEL_DOMAIN} {
    @auth_cookie header_regexp Cookie (?i){$COOKIE_NAME}={$COOKIE_VALUE}
    @auth_query query {$COOKIE_NAME}={$COOKIE_VALUE}
    @authorized expression {header.Cookie}.contains("{$COOKIE_NAME}={$COOKIE_VALUE}") || {query.{$COOKIE_NAME}} == "{$COOKIE_VALUE}"

    header Set-Cookie "{$COOKIE_NAME}={$COOKIE_VALUE}; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000" {
        defer
    }

    @unauthorized not @authorized
    handle @unauthorized {
        respond 444
    }

    handle @authorized {
        reverse_proxy http://127.0.0.1:3000 {
            header_up Host {host}
            header_up X-Real-IP {remote_host}
            header_up X-Forwarded-For {remote_host}
            header_up X-Forwarded-Proto {scheme}
        }
    }
}

# Subscription Domain  
{$SUB_DOMAIN} {
    reverse_proxy http://127.0.0.1:3010 {
        header_up Host {host}
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }

    handle_errors {
        respond 404
    }
}
```

#### 2.3 Node Only Installation

```caddyfile
{
    admin off
    auto_https disable_redirects
    servers :443 {
        listener_wrappers {
            proxy_protocol {
                timeout 5s
                allow 127.0.0.1/8
            }
        }
    }
}

# Selfsteal Domain
{$SELFSTEAL_DOMAIN} {
    bind unix//dev/shm/caddy.sock

    root * /var/www/html
    file_server

    header X-Robots-Tag "noindex, nofollow, noarchive, nosnippet, noimageindex"
}

# Catch-all
:443 {
    bind unix//dev/shm/caddy.sock
    respond 444
}
```

### 3. Docker Compose Updates

#### Current nginx service:
```yaml
remnawave-nginx:
  image: nginx:1.28
  container_name: remnawave-nginx
  hostname: remnawave-nginx
  network_mode: host
  restart: always
  volumes:
    - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    - /etc/letsencrypt/live/domain/fullchain.pem:/etc/nginx/ssl/domain/fullchain.pem:ro
    - /etc/letsencrypt/live/domain/privkey.pem:/etc/nginx/ssl/domain/privkey.pem:ro
    - /dev/shm:/dev/shm:rw
    - /var/www/html:/var/www/html:ro
  command: sh -c 'rm -f /dev/shm/nginx.sock && nginx -g "daemon off;"'
```

#### New Caddy service:
```yaml
remnawave-caddy:
  image: remnawave/caddy:latest  # Custom image with proxy_protocol
  container_name: remnawave-caddy
  hostname: remnawave-caddy
  network_mode: host
  restart: always
  volumes:
    - ./Caddyfile:/etc/caddy/Caddyfile:ro
    - caddy_data:/data
    - caddy_config:/config
    - /dev/shm:/dev/shm:rw
    - /var/www/html:/var/www/html:ro
  environment:
    - PANEL_DOMAIN=${PANEL_DOMAIN}
    - SUB_DOMAIN=${SUB_DOMAIN}
    - SELFSTEAL_DOMAIN=${SELFSTEAL_DOMAIN}
    - COOKIE_NAME=${COOKIE_NAME}
    - COOKIE_VALUE=${COOKIE_VALUE}
    - ACME_EMAIL=${ACME_EMAIL}
  command: sh -c 'rm -f /dev/shm/caddy.sock && caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'
```

### 4. Xray Configuration Update

Change socket path from `nginx.sock` to `caddy.sock`:

```javascript
// Current
realitySettings: {
    dest: "/dev/shm/nginx.sock",
    // ...
}

// New
realitySettings: {
    dest: "/dev/shm/caddy.sock",
    // ...
}
```

### 5. Script Functions to Modify

#### Functions to Remove/Simplify:

| Function | Current Purpose | Action |
|----------|----------------|--------|
| `get_certificates()` | Certbot certificate generation | Remove |
| `check_certificates()` | Check Let's Encrypt certs | Remove |
| `handle_certificates()` | Certificate orchestration | Remove |
| `update_current_certificates()` | Certificate renewal | Remove |
| `generate_new_certificates()` | New cert generation | Remove |
| `fix_letsencrypt_structure()` | Fix LE directory structure | Remove |
| `check_cert_expiry()` | Check cert expiration | Remove |
| `is_wildcard_cert()` | Check wildcard status | Remove |
| `check_api()` | Cloudflare API validation | Remove |

#### Functions to Modify:

| Function | Changes Needed |
|----------|---------------|
| `install_packages()` | Remove certbot, add curl for Caddy health check |
| `install_remnawave()` | Generate Caddyfile instead of nginx.conf |
| `install_remnawave_panel()` | Generate Caddyfile instead of nginx.conf |
| `install_remnawave_node()` | Generate Caddyfile instead of nginx.conf |
| `open_panel_access()` | Modify Caddyfile for port 8443 |
| `close_panel_access()` | Modify Caddyfile to remove port 8443 |
| `create_config_profile()` | Update socket path |

### 6. Language Strings to Update

#### English:
```bash
# Remove
[ERROR_INSTALL_CERTBOT]="Error: Failed to install certbot"
[CERT_FOUND]="Certificates found in /etc/letsencrypt/live/"
[WILDCARD_CERT_FOUND]="Wildcard certificate found..."
[NGINX_CONF_NOT_FOUND]="File nginx.conf not found..."
[NGINX_CONF_ERROR]="Failed to extract parameters from nginx.conf"
[NGINX_CONF_MODIFY_FAILED]="Failed to modify nginx.conf"
[PORT_8443_ALREADY_CONFIGURED]="Port 8443 already configured in nginx.conf"

# Add
[CADDY_CONFIG_NOT_FOUND]="Caddyfile not found in $dir"
[CADDY_CONFIG_ERROR]="Failed to extract parameters from Caddyfile"
[CADDY_CONFIG_MODIFY_FAILED]="Failed to modify Caddyfile"
[CADDY_CERT_PENDING]="Waiting for automatic certificate provisioning..."
[CADDY_CERT_SUCCESS]="Caddy obtained certificates automatically"

# Update
[CERT_METHOD_PROMPT]="Enter email for Let's Encrypt notifications:"
```

#### Russian:
```bash
# Similar updates for Russian translations
[CADDY_CONFIG_NOT_FOUND]="Файл Caddyfile не найден в $dir"
[CADDY_CONFIG_ERROR]="Не удалось извлечь параметры из Caddyfile"
[CADDY_CONFIG_MODIFY_FAILED]="Не удалось изменить Caddyfile"
[CADDY_CERT_PENDING]="Ожидание автоматического получения сертификатов..."
[CADDY_CERT_SUCCESS]="Caddy автоматически получил сертификаты"
```

### 7. New Installation Flow

#### Before (with nginx + certbot):
```
1. Install packages (including certbot)
2. Ask for domain names
3. Choose certificate method (Cloudflare/ACME)
4. Generate certificates with certbot
5. Create nginx.conf
6. Create docker-compose.yml with cert mounts
7. Start containers
8. Add cron for renewal
```

#### After (with Caddy):
```
1. Install packages (no certbot needed)
2. Ask for domain names
3. Ask for ACME email (for Let's Encrypt notifications)
4. Create Caddyfile with domains
5. Create docker-compose.yml (no cert mounts)
6. Start containers
7. Caddy automatically obtains certificates
```

---

## Implementation Phases

### Phase 1: Preparation
- [ ] Create custom Caddy Docker image with proxy_protocol module
- [ ] Push image to Docker Hub as `remnawave/caddy:latest`
- [ ] Test Caddyfile templates locally

### Phase 2: Core Migration
- [ ] Update `install_packages()` function
- [ ] Remove certificate management functions
- [ ] Create Caddyfile generation functions
- [ ] Update docker-compose generation
- [ ] Update Xray socket path references

### Phase 3: Language and UI
- [ ] Update English language strings
- [ ] Update Russian language strings
- [ ] Update menu prompts

### Phase 4: Auxiliary Functions
- [ ] Update `open_panel_access()` for Caddy
- [ ] Update `close_panel_access()` for Caddy
- [ ] Update certificate management menu (simplify or remove)

### Phase 5: Documentation
- [ ] Update README.md
- [ ] Update README-RU.md
- [ ] Update documentation site content

### Phase 6: Testing
- [ ] Test Panel + Node installation
- [ ] Test Panel only installation
- [ ] Test Node only installation
- [ ] Test certificate auto-renewal
- [ ] Test port 8443 access feature

---

## Risk Mitigation

### Potential Issues

1. **Proxy Protocol Module**: Standard Caddy image lacks proxy_protocol support
   - **Solution**: Build and publish custom Caddy image

2. **Unix Socket Permissions**: Caddy may have different socket permissions
   - **Solution**: Test and adjust container user/permissions

3. **Cookie-based Auth**: Caddyfile syntax differs from nginx
   - **Solution**: Thoroughly test authentication flow

4. **Wildcard Certificates**: Caddy handles wildcards differently
   - **Solution**: For panel-only, use individual certs (simpler)

5. **Migration for Existing Users**: Current nginx configs won't work
   - **Solution**: Document migration steps, provide reinstall option

### Rollback Plan

If issues arise during migration:
1. Revert to previous script version
2. nginx containers will continue working
3. Provide documentation for manual nginx reinstall

---

## Files to Create/Modify

### New Files
- `docker/Dockerfile.caddy` - Custom Caddy image build
- Template Caddyfile snippets (embedded in script)

### Modified Files
- `install_remnawave.sh` - Main script (major changes)
- `README.md` - Documentation update
- `README-RU.md` - Russian documentation update

### Deleted Concepts (code sections to remove)
- All certbot-related code
- nginx.conf generation
- Certificate mounting in docker-compose
- Cron job setup for cert renewal
- Cloudflare API validation

---

## Estimated Changes Summary

| Category | Lines to Remove | Lines to Add | Net Change |
|----------|-----------------|--------------|------------|
| Certificate Management | ~400 | ~20 | -380 |
| Config Generation | ~250 | ~200 | -50 |
| Docker Compose | ~50 | ~60 | +10 |
| Language Strings | ~30 | ~20 | -10 |
| Documentation | - | ~50 | +50 |
| **Total** | **~730** | **~350** | **~-380** |

The migration will result in approximately 380 fewer lines of code, making the script significantly simpler and more maintainable.

---

## Next Steps

1. Review and approve this plan
2. Create custom Caddy Docker image
3. Begin implementation in phases
4. Test each installation scenario
5. Update documentation
6. Release new version

---

*Plan created: 2025-12-06*
*Version: 1.0*
