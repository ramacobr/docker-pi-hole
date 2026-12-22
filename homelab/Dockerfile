# Pi-hole oficial com os pacotes do Alpine atualizados.
# Para pegar correções novas: docker compose build --pull --no-cache pihole
FROM pihole/pihole:2026.12.0
# Versões mínimas que corrigem CVEs: o build falha se alguma não vier.
RUN apk upgrade --no-cache \
 && apk info -e 'busybox>=1.37.0-r35' \
 && apk info -e 'ssl_client>=1.37.0-r35' \
 && apk info -e 'krb5-libs>=1.22.5-r0'
