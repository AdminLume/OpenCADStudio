# Construction de la version web d'Open CAD Studio pour le TEST de Lume (staging seulement).
# Rien du code du CAD n'est modifié : on le compile tel quel, servi sous /cad-app/.
# Licence : GPL-3.0, voir LICENSE et NOTICE-LUME.md.

FROM rust:1-bookworm AS build
RUN apt-get update && apt-get install -y --no-install-recommends python3 && rm -rf /var/lib/apt/lists/*
RUN rustup target add wasm32-unknown-unknown
ARG TRUNK_VERSION=v0.22.2
RUN curl -fsSL "https://github.com/trunk-rs/trunk/releases/download/${TRUNK_VERSION}/trunk-x86_64-unknown-linux-gnu.tar.gz" \
      | tar -xz -C /usr/local/bin trunk
WORKDIR /src
COPY . .
# wasm-bindgen doit avoir exactement la version du Cargo.lock, comme dans pages.yml.
RUN WB=$(sed -n '/name = "wasm-bindgen"/{n;s/version = "\(.*\)"/\1/p;q;}' Cargo.lock) \
 && test -n "$WB" \
 && curl -fsSL "https://github.com/wasm-bindgen/wasm-bindgen/releases/download/${WB}/wasm-bindgen-${WB}-x86_64-unknown-linux-musl.tar.gz" \
      | tar -xz -C /tmp \
 && cp "/tmp/wasm-bindgen-${WB}-x86_64-unknown-linux-musl/wasm-bindgen" /usr/local/bin/
RUN trunk build --locked --release --public-url /cad-app/ --dist dist/cad-app --html-output index.html web-app.html
RUN echo "Taille du bundle :" && du -sh dist/cad-app && ls -la dist/cad-app | sort -k5 -n -r | head -8

FROM caddy:2-alpine
COPY lume/Caddyfile /etc/caddy/Caddyfile
COPY --from=build /src/dist /srv
