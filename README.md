# Awesome-Origin-Server-Protection-Caching

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Origin-Server-Protection-Caching?style=flat-square&color=yellow" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Origin-Server-Protection-Caching?style=flat-square&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Origin-Server-Protection-Caching?style=flat-square&color=red" alt="Issues" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Origin-Server-Protection-Caching?style=flat-square&color=green" alt="Last Commit" />
  <img src="https://img.shields.io/badge/License-MIT-brightgreen?style=flat-square" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 🎯 Sector Overview & Market Dynamics

The **Origin Server Protection & Caching** market is estimated at **$8–12B annually** (subset of the broader $20B+ CDN market). The sector is **moderately concentrated** at the top tier—Cloudflare, Akamai, Fastly, and AWS control the majority of enterprise shield/tiered-cache revenue—while the self-hosted caching proxy layer (Varnish, NGINX, Traffic Server, Envoy, Traefik, Caddy) remains **highly fragmented** with no single winner-take-all dynamic.

---

## 📊 SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|-------------------------|----------------------------------|-------------|
| **Akamai SureRoute** | ~$3,000+/mo (enterprise contract) | No free tier; 30-day POC trial with limited traffic | **~$3.6B revenue (2023)** / ~$16B market cap | Route optimization for non-cacheable content. Tests multiple paths via race mechanism (SRTO). Race TTL default 30 min. Best for dynamic, uncacheable traffic on Akamai. |
| **Cloudflare Smart Shield** | $200/mo (Pro) + $5/mo per 1M requests for Tiered Cache | **Free plan**: 100 GB bandwidth/mo, 3 tiered cache nodes, no Smart Shield. 14-day trial on Pro. | **~$1.3B revenue (2023)** / ~$28B market cap | Smart Tiered Cache organizes DCs into upper/lower tiers. Connection reuse, Argo Smart Routing, Cache Reserve, Health Checks (Pro+), Dedicated Egress IPs (Enterprise). |
| **AWS CloudFront Origin Shield** | $0.0075 per 10,000 requests (US-East) + data transfer | **Free tier**: 1 TB data transfer/mo, 10M requests/mo for 12 months (AWS Free Tier). No separate Origin Shield free tier. | **~$90B+ revenue (AWS 2023)** / ~$1.9T market cap (Amazon) | Additional caching layer collapsing concurrent requests. Regional selection. Extra charges apply. Limitations: no gRPC, not for low-cacheability content. |
| **Fastly Shielding** | $50/mo minimum + $0.12/GB (shield egress) | **Free trial**: $50 credit for 30 days (up to ~400 GB). No permanent free tier. | **~$430M revenue (2023)** / ~$2.5B market cap | Single designated shield POP funnels requests. Warm connections reduce setup latency. Multi-CDN coordination. Reports 99%+ edge hit ratio with shielding. |
| **Edgio (formerly Limelight)** | Custom enterprise pricing (~$0.05–$0.10/GB) | **Free trial**: 30 days, 5 TB bandwidth. No permanent free tier. | **~$200M revenue (2023)** / ~$300M market cap | Regional shields (`shields.apac`, `shields.us_east`) configured in `edgio.config.js`. Per-origin shield POP assignment. |
| **Bunny.net Origin Shield** | $0.01/GB (shield traffic) + $1/mo per zone | **Free tier**: 1 TB bandwidth/mo, 1M requests/mo forever. Origin Shield included in free tier. | **~$50M+ ARR (est. 2023)** / Private | Shield location contacts origin instead of edge. Headers: `CDN-ServerId`, `CDN-ServerZone`. Transparent visitor headers preserved. |
| **KeyCDN Origin Shield** | $0.04/GB (first 10 TB) | **Free trial**: 30 days, 250 GB. No permanent free tier. | **~$30M+ ARR (est.)** / Private | Predefined shield servers pull from origin. `X-Shield: active` header. Simple API toggle. |
| **Imperva (Origin Secret / mTLS)** | ~$3,000+/mo (WAF + Origin Protection bundle) | **Free trial**: 30-day WAF trial. No permanent free tier for Origin Secret. | **~$450M revenue (2023, Thales)** / Part of Thales (~€18B) | Origin Secret header validation. mTLS for higher security. Application-layer only—does not prevent direct network access if origin IP discovered. |

> **Note**: Pricing reflects publicly available 2024/2025 data. Enterprise contracts vary significantly. Always verify current pricing on vendor sites.

---

## 🛠️ Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Caddy](https://github.com/caddyserver/caddy)** | [![Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social)](https://github.com/caddyserver/caddy/stargazers) | 80,189 ⭐ Fast, extensible multi-platform HTTP/1-2-3 web server with automatic HTTPS. Reverse proxy with caching via `caddy-cache` plugin. |
| **[Traefik](https://github.com/traefik/traefik)** | [![Stars](https://img.shields.io/github/stars/traefik/traefik?style=social)](https://github.com/traefik/traefik/stargazers) | 65,992 ⭐ Cloud-native application proxy. Built-in caching middleware, Kubernetes Ingress, Let's Encrypt, metrics. |
| **[NGINX](https://github.com/nginx/nginx)** | [![Stars](https://img.shields.io/github/stars/nginx/nginx?style=social)](https://github.com/nginx/nginx/stargazers) | 34,515 ⭐ Built-in caching reverse proxy (`proxy_cache`). `proxy_cache_lock` for request collapsing. `stale-while-revalidate`, `stale-if-error`. |
| **[Envoy](https://github.com/envoyproxy/envoy)** | [![Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social)](https://github.com/envoyproxy/envoy/stargazers) | 29,395 ⭐ Cloud-native high-performance edge/middle/service proxy. HTTP caching filter, request coalescing via `merge_slashes` and cache config. CNCF graduated. |
| **[Tengine](https://github.com/alibaba/tengine)** | [![Stars](https://img.shields.io/github/stars/alibaba/tengine?style=social)](https://github.com/alibaba/tengine/stargazers) | 13,460 ⭐ High-performance web server/reverse proxy, 100% NGINX-compatible. Dynamic module loading, advanced caching, health checks. |
| **[HAProxy](https://github.com/haproxy/haproxy)** | [![Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social)](https://github.com/haproxy/haproxy/stargazers) | 7,064 ⭐ Load balancer with caching via `cache` section. Primarily a proxy, not dedicated cache. Request coalescing via `http-reuse`. |
| **[Varnish Cache](https://github.com/varnishcache/varnish-cache)** | [![Stars](https://img.shields.io/github/stars/varnishcache/varnish-cache?style=social)](https://github.com/varnishcache/varnish-cache/stargazers) | 4,033 ⭐ Established HTTP accelerator & caching proxy. **Request coalescing** consolidates concurrent misses. **Grace mode** serves stale during origin failure. VCL for customization. |
| **[Apache Traffic Server](https://github.com/apache/trafficserver)** | [![Stars](https://img.shields.io/github/stars/apache/trafficserver?style=social)](https://github.com/apache/trafficserver/stargazers) | 2,005 ⭐ Caching proxy & CDN origin server. Large-scale caching hierarchies, HTTP/1.1 & HTTP/2. Higher config complexity. |
| **[Squid Cache](https://github.com/squid-cache/squid)** | [![Stars](https://img.shields.io/github/stars/squid-cache/squid?style=social)](https://github.com/squid-cache/squid/stargazers) | 3,188 ⭐ Established caching proxy with hierarchy support (ICP/HTCP). Widely deployed, older architecture. |

> **Stars_Counts fetched Dec 2024**. Sorted by GitHub_Stars descending. Badges link to each repo's stargazers page.

---

## 💡 Frameworks for Building Custom Systems

| Use Case | Recommended Tool |
|----------|------------------|
| **Request coalescing + stale-while-revalidate (mature)** | **Varnish Cache** — Grace mode, VCL, battle-tested |
| **Teams already on NGINX** | **NGINX** — `proxy_cache_lock` + `proxy_cache_use_stale` = coalescing + resilience |
| **Large-scale caching hierarchies** | **Apache Traffic Server** — CDN-grade proxy, clustering |
| **Cloud-native / Kubernetes ingress + caching** | **Traefik** or **Envoy** — Native K8s integration, middleware caching |
| **Automatic HTTPS + simple reverse proxy caching** | **Caddy** — Zero-config TLS, extensible via plugins |
| **NGINX-compatible with extra features** | **Tengine** — Dynamic modules, advanced health checks |

> ⚠️ **No open-source project provides global shield POP selection or anycast routing.** Cloudflare Smart Tiered Cache and Fastly Shield POP designation are proprietary network infrastructure. Open-source gives you the caching engine at a single location; commercial shields give you the global aggregation point.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing table format).
3. **Include**: Name, link, 1–2 sentence description, SaaS vs open-source, pricing/free tier (for SaaS), GitHub_Stars (for OSS).
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## 📋 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Caching vs. route optimization are distinct**: Varnish, NGINX, CloudFront Origin Shield **cache** content and collapse requests. Akamai SureRoute **optimizes routes** for non-cacheable content — it does not cache. These solve different problems.
- **Origin Shield is not always a fit**: CloudFront explicitly warns it may not suit dynamic content, low cacheability, or infrequently requested content. Evaluate your cache hit ratio and traffic patterns before enabling.
- **Imperva Origin Secret is application-layer only**: It validates requests came through Imperva but **does not prevent direct network-level access** if the origin IP is discovered. Imperva-to-Origin mTLS is available for higher security.
- **Open-source proxies run at a single location**: Varnish, NGINX, Traffic Server, Envoy, Traefik, Caddy provide request coalescing and stale serving at the location you provision. They do not provide global shield POP selection, anycast routing, or multi-CDN coordination—those require commercial CDN infrastructure.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Origin-Server-Protection-Caching&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Origin-Server-Protection-Caching&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Origin-Server-Protection-Caching&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Origin-Server-Protection-Caching&type=date&legend=top-left)

---

## 🙏 Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps maintain and expand this resource for platform engineers, SREs, and architects evaluating origin protection and caching infrastructure.

---

**Made for platform engineers, SREs, and architects evaluating origin protection and caching infrastructure.**  
Let's be honest about the gap between self-hosted caching proxies and commercial shield POP networks.
