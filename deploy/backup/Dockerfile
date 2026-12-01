FROM postgres:17.12-alpine@sha256:f9cf3e1f0066f0eb0c48707d864f0ac5941e9ff454a072077d97a4d278d07d73

COPY backup.sh /usr/local/bin/nfnn-backup
COPY revoke-restored-credentials.sql /usr/local/share/nfnn/revoke-restored-credentials.sql
COPY carry-forward.sql /usr/local/share/nfnn/carry-forward.sql
RUN apk add --no-cache age && chmod 0755 /usr/local/bin/nfnn-backup \
    && chmod 0644 /usr/local/share/nfnn/revoke-restored-credentials.sql /usr/local/share/nfnn/carry-forward.sql

ENTRYPOINT ["/usr/local/bin/nfnn-backup"]
