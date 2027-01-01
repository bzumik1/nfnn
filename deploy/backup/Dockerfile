FROM postgres:17.12-alpine@sha256:84962f84a57fd2e6333de040999ad81cb6497e10bbf428579955fec06c5db325

COPY backup.sh /usr/local/bin/nfnn-backup
COPY revoke-restored-credentials.sql /usr/local/share/nfnn/revoke-restored-credentials.sql
COPY carry-forward.sql /usr/local/share/nfnn/carry-forward.sql
RUN apk add --no-cache age && chmod 0755 /usr/local/bin/nfnn-backup \
    && chmod 0644 /usr/local/share/nfnn/revoke-restored-credentials.sql /usr/local/share/nfnn/carry-forward.sql

ENTRYPOINT ["/usr/local/bin/nfnn-backup"]
