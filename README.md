# Energicotel maintenance page

Self-contained `index.html`: embedded CSS and official logo, no JavaScript, fonts, remote requests, backend or build step. Open it directly to review. Previews are in `previews/`.

## Verified sources (9 December 2026)

- Logo: https://www.energicotel.com/wp-content/uploads/2023/03/out-scaled-e1769520373870.jpg (downloaded directly; original retained).
- Main phone +250 786 420 337 and Gacuriro KG 436 St: https://www.energicotel.com/
- Email energicotel@epcafrica.com and P.O. Box 855 Kigali: official group-hosted company profile, https://www.epcafrica.com/files/EnergicotelCP_2022.pdf (retained locally). Email is published here; mailbox deliverability has not been tested.
- Address corroboration: company supplementary prospectus https://energicotel.com/wp-content/uploads/2025/09/ECTS-Sup-Prospectus_Final-1.pdf and Rwanda official industrial property journal of 12 November 2026.
- Primary sampled logo colors: blue #0E76BD and cyan #25AAE3. Green and orange accents follow the logo; text uses darker accessible neutral tones.

## Coolify deployment — after preview review

1. Create a separate application in the intended project/environment, using this repository and the **Dockerfile** build pack. Set Dockerfile location `/Dockerfile`, build context `/`, and application port **8080**. No build command, environment variables, database, persistent volume or host port is needed.
2. Set the Coolify health check path to `/healthz`, port 8080, expecting 200. The public page intentionally returns 503; do not use `/` as the health check.
3. Build and test this isolated application on a temporary review hostname first. Do not attach the production hostname to two running applications.
4. Before cutover, record the existing domain, proxy, certificate and application settings. Confirm the old WordPress application is stopped; keep it stopped. Do not delete its data, reuse its runtime or start its database. Do not stop any shared database or proxy used by other applications.
5. Assign only the existing Energicotel hostnames (energicotel.com and, if currently configured, www.energicotel.com) to the new application. Preserve existing DNS and Coolify HTTPS/proxy configuration. Do not restart or reconfigure unrelated applications or the shared proxy globally.
6. Verify both HTTPS hostnames, certificate validity and headers after cutover. If routing needs rollback, restore the recorded routing configuration; do not restart WordPress without explicit authorization.

```sh
curl -sS -D - -o /dev/null https://energicotel.com/
curl -sS -D - -o /dev/null https://energicotel.com/previous-page
```

Both public paths must return **503**, `Retry-After: 3600`, `Cache-Control: no-store, max-age=0`, the security headers, and the maintenance HTML. Confirm `/wp-admin/`, `/wp-login.php`, and unknown URLs also return the maintenance page, and do not expose legacy files. `/healthz` is the sole intentional 200 response. HTTPS is terminated by the existing Coolify proxy; no certificate configuration is embedded in this image.

## Local container verification

```sh
docker build -t energicotel-maintenance .
docker run --rm --name energicotel-maintenance-preview -p 127.0.0.1:8080:8080 energicotel-maintenance
curl -i http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/healthz
```

The runtime uses unprivileged Nginx. Only `index.html` and `nginx.conf` enter the image. The upstream stable-alpine image tag should be resolved to a reviewed digest in the deployment environment for repeatable builds.

## Validation performed

Rendered in Chromium at 1440×900, 768×1024, 390×844 and 320×780. Logo loads; contact links are correct; no horizontal overflow at any tested size. Desktop fits one screen; mobile scrolls naturally. Desktop/mobile screenshots inspected. CSP style hash generated from the exact embedded stylesheet; regenerate it after CSS edits.

Docker engine was unavailable locally, so image build, Nginx configuration execution, HTTP headers, and Coolify/proxy behavior remain to be verified. No VPS, DNS, WordPress, domain, HTTPS or other application settings were changed. Deployment is pending the requested preview review and access to the intended Coolify instance.

## Animation update
CSS entrance transitions, orbiting energy illustration, status pulse and animated brand accents. A keyboard-accessible Pause animations checkbox pauses all effects; prefers-reduced-motion disables animations and transitions. Both behaviors verified in Chromium. No external imagery or video added; the official logo remains unchanged. Updated responsive previews retained.

## Official project photographs
Two photographs are embedded as optimized WebP data in index.html, extracted from the official Energicotel 2022 company profile (pages 2 and 3): a hydroelectric facility and the Rusumo Falls project. They load without external requests. Original profile retained as company-profile.pdf. Responsive photo layout verified at desktop, tablet and mobile sizes.

## Photo sliders
The two original photo frames now cycle through four official company-profile photos: hydroelectric facility, Rusumo Falls construction, gas infrastructure and the corporate bond event. CSS crossfades advance every six seconds. Radio controls select a photo pair or Auto; the footer pause control and reduced-motion preference work with the slideshow. All eight embedded image elements, manual selection, pause and reduced-motion behavior verified in Chromium.
