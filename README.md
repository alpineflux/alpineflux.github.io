# alpineflux.github.io

Static GitHub Pages host for the Tesla Fleet API EC P-256 **public key** used by Home Assistant's Tesla Fleet integration.

## Hosted path

- `/.well-known/appspecific/com.tesla.3p.public-key.pem`

## Security

- **Public key only.** Never commit `tesla_fleet.key` or any private key to this repository.
- `.nojekyll` is present at the repository root so GitHub Pages serves `.well-known/` without Jekyll filtering it out.

## Tesla Developer Portal values

- **Allowed Origin URL:** `https://alpineflux.github.io/`
- **Allowed Redirect URI:** `https://my.home-assistant.io/redirect/oauth`
- **OAuth Grant Types:** Authorization Code, Machine-to-Machine

## Home Assistant Tesla Fleet values

- **Domain:** `alpineflux.github.io`
- **Virtual key pairing URL (late-2023+ vehicles):** `https://tesla.com/_ak/alpineflux.github.io`
