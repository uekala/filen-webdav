# Offizielles rclone-Image (Alpine, Multi-Arch). Filen ist ab rclone 1.73 ein eigenes Backend.
ARG RCLONE_VERSION=1.76.0
FROM rclone/rclone:${RCLONE_VERSION}

# python3 + exiftool für die Fotosortierung, tzdata für die Ortszeit
RUN apk add --no-cache jq python3 exiftool tzdata

COPY run.sh fotosortierer.py onedrive.py filen_ordnen.py /
RUN chmod +x /run.sh /fotosortierer.py /onedrive.py /filen_ordnen.py

LABEL io.hass.type="addon" \
      io.hass.name="Filen WebDAV"

# Container-Prüfung: Der WebDAV-Server muss auf Port 8080 antworten. Ohne Anmeldung kommt 401, das zählt als
# gesund; erst keine Antwort oder ein Serverfehler (5xx) gilt als Fehlschlag. Die Startphase ist großzügig, weil
# run.sh vorher die Anmeldung bei Filen prüft.
HEALTHCHECK --interval=60s --timeout=10s --start-period=120s --retries=3 \
    CMD ["python3", "-c", "import http.client,sys; c=http.client.HTTPConnection('127.0.0.1', 8080, timeout=8); c.request('OPTIONS', '/'); sys.exit(0 if c.getresponse().status < 500 else 1)"]

ENTRYPOINT []
CMD ["/run.sh"]
