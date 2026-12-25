# homelab_nginx
Nginx + certbot!

## Steps

1. Prepare your target environment, with port 80 exposed to your domain

2. Generate initial certs

        export EMAIL=MY_EMAIL
        export DOMAIN=MY_DOMAIN
        docker run --rm \
            -p 80:80 \
            -v "./certbot/conf/:/etc/letsencrypt/" \
            -v "./certbot/www/:/var/www/certbot/" \
            -e EMAIL \
            -e DOMAIN \
            certbot/certbot \
                certonly \
                    --standalone \
                    --non-interactive \
                    --agree-tos \
                    --preferred-challenges http \
                    --expand \
                    --email $EMAIL \
                    -w /var/www/certbot/ \
                    -d $DOMAIN \
                    -d opnsense.$DOMAIN \
                    -d prox.$DOMAIN \
                    -d pihole.$DOMAIN \
                    -d unifi.$DOMAIN \
                    -d jenkins.$DOMAIN \
                    -d qbittorrent.$DOMAIN \
                    -d jackett.$DOMAIN \
                    -d radarr.$DOMAIN \
                    -d sonarr.$DOMAIN \
                    -d lidarr.$DOMAIN \
                    -d bazarr.$DOMAIN \
                    -d jellyfin.$DOMAIN \
                    -d bookstack.$DOMAIN \
                    -d wekan.$DOMAIN \
                    -d scraper.$DOMAIN \
                    -d crystalline.$DOMAIN \
                    -d immich.$DOMAIN

3. Verify newly created dirs (certs stored in `live`)

        ls -lh certbot/conf/
        total 20K
        drwx------ 4 4.0K Dec 23 21:27 accounts
        drwx------ 3 4.0K Dec 23 21:29 archive
        drwx------ 3 4.0K Dec 23 21:29 live
        drwxr-xr-x 2 4.0K Dec 23 21:29 renewal
        drwxr-xr-x 5 4.0K Dec 23 21:21 renewal-hooks

4. Start docker compose as you would normally



## Links

- https://cycloss.hashnode.dev/setting-up-free-auto-renewing-tlsssl-certificates-with-docker-docker-compose-certbot-cron-and-nginx
- https://github.com/cycloss/tls-auto-renew
