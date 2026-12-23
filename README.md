# homelab_nginx
Nginx config!

## Steps

1. Prepare your target environment, with port 80 exposed

2. Generate initial certs (internet facing to verify domain)

        docker run -it --rm \
            -p 80:80 \
            -v "./certbot/conf/:/etc/letsencrypt/" \
            -v "./certbot/www/:/var/www/certbot/" \
            certbot/certbot \
                certonly
                    --standalone \
                    --non-interactive \
                    --email YOUR_EMAIL_HERE \
                    --agree-tos \
                    --preferred-challenges http \
                    -w /var/www/certbot/
                    -d YOUR_DOMAIN_HERE \
                    --dry-run

3. ???

        pass

## Links

- https://cycloss.hashnode.dev/setting-up-free-auto-renewing-tlsssl-certificates-with-docker-docker-compose-certbot-cron-and-nginx
- https://github.com/cycloss/tls-auto-renew
