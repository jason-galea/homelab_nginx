# homelab_nginx
Repo containing local Nginx configuration, to be run via Portainer

## Steps

1. Generate initial certs. This launches an internet-available certbot container on port 80, so the domain can be verified.

        docker run --rm -it \
            -p 80:80 \
            -v

2. asd

        asd