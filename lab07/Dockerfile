FROM alpine:3.22
ARG API_KEY
# Krok budowania, który potrzebuje klucza (np. pobranie prywatnej zależności)
RUN test -n "$API_KEY" && echo "pobieram zależność z kluczem o długości ${#API_KEY}"
