# simple-proxy

A simple reverse proxy to bypass CORS, used by [movie-web](https://movie-web.app) and [P-Stream](https://pstream.org).

Read the documentation at https://docs.pstream.org/proxy/introduction

## Features

- **Multi-platform deployment**: Deployable on many platforms thanks to Nitro.
- **Header rewrites**: Read and write protected headers.
- **CORS bypass**: Always allows browsers to send requests through the proxy.
- **Bot security**: Secure your proxy with Turnstile to prevent bot usage.
- **m3u8 stream parsing**: Parse and bypass m3u8 stream restrictions to ensure the IP is not blocked by the CDN (may require hosting on a VPS).
- **TLS segment caching**: Caching of TLS segments.

> [!WARNING]
> Turnstile integration only works properly with Cloudflare Workers as the platform.

## Supported Platforms

- Cloudflare Workers
- AWS Lambda
- Node.js
- Netlify Edge Functions

## Configuration

Configure environment variables in your `.env` file:

- `DISABLE_CACHE=true` – Disables caching of TLS segments.