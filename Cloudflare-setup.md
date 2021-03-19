# Caching

## Caching Level

- `Standard`, because query strings modify images

# Page Rules

- `www.crafatar.com/*`
  - Permanent 301 redirect to `https://crafatar.com`
- *crafatar.com/*
  - Cache expiration: 1 hour (same as our `caching.browser` config)
  - Cache level: Cache everything (required to cache html)
- `http://*crafatar.com/`
  - Always uses https
  - This redirects requests to `/` to https while allowing image requests via http
