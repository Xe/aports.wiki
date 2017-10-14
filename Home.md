Welcome to the aports wiki!

This contains custom packages for tools and utilities I find useful that don't exist on Alpine Linux.

## How to add this repo:

First, add the keys:

```dockerfile
RUN apk add -U --no-cache wget \
     && wget https://xena.greedo.xeserv.us/pkg/alpine/edge/core/x86_64/xeserv-keys-1.4-r0.apk \
     && apk add --allow-untrusted ./xeserv-keys-1.4-r0.apk \
     && rm ./xeserv-keys-1.4-r0.apk \
     && apk del wget
```

Or paste the shell command into your shell prompt of choice.

Next, add the following lines to the end of `/etc/apk/repositories`:

```
https://xena.greedo.xeserv.us/pkg/alpine/edge/core
```

Ensure `ca-certificates` is installed. (`apk add --no-cache ca-certificates`)

You should now have access to the packages in `core`.