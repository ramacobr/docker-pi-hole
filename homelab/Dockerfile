# Pi-hole oficial com os pacotes do Alpine atualizados.
# Para pegar correções novas: docker compose build --pull --no-cache pihole
FROM pihole/pihole:2026.11.0
# A versão mínima do krb5-libs corrige 7 CVEs; o build falha se ela não vier.
RUN apk upgrade --no-cache \
 && v=$(apk list -I krb5-libs | sed -n 's/^krb5-libs-\([^ ]*\) .*/\1/p') \
 && [ -n "$v" ] && [ "$(apk version -t "$v" 1.22.4-r0)" != "<" ]
