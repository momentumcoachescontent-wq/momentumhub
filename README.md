# Momentum Hub — momentumhub.cloud

**Hub central del ecosistema Momentum.** Sitio principal en [momentumhub.cloud](https://momentumhub.cloud), desplegado en Cloudflare Pages desde este repositorio.

---

## Stack

- HTML / CSS / JS vanilla (sin dependencias, máxima velocidad)
- Deployment: **Cloudflare Pages** (CI/CD automático desde `main`)
- Dominio: **momentumhub.cloud** (DNS en Hostinger)

## Estructura

```
momentumhub/
├── index.html      # Sitio completo (single-page)
├── _headers        # Configuración de headers HTTP para Cloudflare Pages
└── README.md
```

## Despliegue

Cada push a `main` desencadena un despliegue automático en Cloudflare Pages.

```
main → Cloudflare Pages → momentumhub.cloud
```

## Ecosistema

| Producto | Dominio | Plataforma |
|---|---|---|
| Hub (este repo) | momentumhub.cloud | Cloudflare Pages |
| MADM Web | madm.momentumhub.cloud | Cloudflare Pages |
| MADM App | app.madm.momentumhub.cloud | Lovable |
| Arithmos | arithmos.momentumhub.cloud | Lovable |
| TheSpot | thespot.momentumhub.cloud | Lovable |
| n8n | automation.momentumhub.cloud | VPS/EasyPanel |
| OpenClaw | ai.momentumhub.cloud | VPS/EasyPanel |

## Owner

- Repo org: `momentumcoachescontent-wq`
- Plataforma DNS: Hostinger
- Infraestructura: VPS EasyPanel + Supabase
