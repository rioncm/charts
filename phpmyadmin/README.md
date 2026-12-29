# phpMyAdmin Helm Chart

This chart deploys phpMyAdmin as a web UI for MySQL/MariaDB. The chart contains annotations in the ingress specfic to my enviornment. 

## Image tag note

The official `phpmyadmin/phpmyadmin` image uses Apache in the default tags (for example `5.2.3`). Tags with `-fpm` are for PHP-FPM and require a separate web server. This chart pins to `5.2.3` by default.

## Prerequisites

- Kubernetes 1.22+
- Helm 3

## Install

```bash
helm install phpmyadmin ./phpmyadmin -n phpmyadmin --create-namespace
```

## Upgrade

```bash
helm upgrade phpmyadmin ./phpmyadmin -n phpmyadmin
```

## Configuration

Edit `values.yaml` or start from the example:

```bash
helm install phpmyadmin ./phpmyadmin -n phpmyadmin -f values-example.yaml
```

Key values:

- `image.tag`: Pin the phpMyAdmin version (Apache-based tags by default)
- `env`: Use `PMA_HOST`, `PMA_PORT`, `PMA_USER`, `PMA_PASSWORD` as needed
- `ingress.*`: Ingress hosts, TLS, and annotations
- `resources`: Requests/limits for a low-traffic deployment
- `autoscaling.*`: HPA configuration

## Security context note

The official phpMyAdmin Apache image runs as root by default to bind to port 80. If you need non-root execution, use a hardened image or adjust the image and container port, then set `securityContext.runAsNonRoot` and `securityContext.runAsUser` accordingly.

## Defaults

- Ingress annotations default to internal Traefik + cert-manager settings.
- Pod scheduling avoids control-plane nodes by default.

## Notes

phpMyAdmin is stateless in this configuration; no PVC is created.
