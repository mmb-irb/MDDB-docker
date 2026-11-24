# Base docker with miniconda
FROM docker.io/continuumio/miniconda3:latest

# Define working dir
WORKDIR /app

# Upgrade the base image system packages to get security fixes (e.g. brotli, openssl)
# and install Node.js
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y curl && \
    curl -sL https://deb.nodesource.com/setup_26.x | bash - && \
    apt-get install -y nodejs

# Upgrade the brotli libraries of the base conda environment to get security fixes (CVE-2026-111497):
# the miniconda image can ship them older than the 'defaults' channel
RUN conda update -n base -y libbrotlicommon libbrotlidec libbrotlienc && conda clean -afy

# Version argument
ARG VERSION

# If version is set, wget the specific version of the loader
# Otherwise, use the latest version
RUN if [ -z "$VERSION" ]; then \
        echo "No VERSION provided, fetching latest release..." && \
        LATEST_TAG=$(curl -s "https://api.github.com/repos/mmb-irb/MDDB-loader/releases/latest" \
            | grep -m 1 '"tag_name":' \
            | sed -E 's/.*"tag_name": "v?([^"]+)".*/\1/') && \
        if [ -z "$LATEST_TAG" ]; then \
            echo "No releases found, fetching latest tag..." && \
            LATEST_TAG=$(curl -s "https://api.github.com/repos/mmb-irb/MDDB-loader/tags?per_page=100" \
                | grep '"name":' \
                | sed -E 's/.*"name": "v?([^"]+)".*/\1/' \
                | grep -E '^[0-9]+(\.[0-9]+)*$' \
                | sort -V | tail -n 1); \
        fi && \
        if [ -z "$LATEST_TAG" ]; then \
            echo "Failed to fetch latest tag, using master branch" && \
            git clone --branch master --depth 1 https://github.com/mmb-irb/MDDB-loader.git && \
            echo "master" > version.txt; \
        else \
            echo "Using latest tag: $LATEST_TAG" && \
            echo "$LATEST_TAG" > version.txt && \
            git clone --branch "v$LATEST_TAG" --depth 1 https://github.com/mmb-irb/MDDB-loader.git; \
        fi; \
    else \
        git clone --branch "v${VERSION}" --depth 1 https://github.com/mmb-irb/MDDB-loader.git; \
        echo "$VERSION" > version.txt; \
    fi

# Loader versions before 0.0.9 read trajectories with GROMACS ("gmx dump"), which this image no longer has:
# stop here instead of building an image that fails on its first load. "master" has the decoder of 0.0.9
RUN LOADER_VERSION=$(cat version.txt) && \
    if echo "$LOADER_VERSION" | grep -Eq '^[0-9]+(\.[0-9]+)*$' && \
        [ "$(printf '%s\n' 0.0.9 "$LOADER_VERSION" | sort -V | head -n 1)" != "0.0.9" ]; then \
        echo "Loader v$LOADER_VERSION needs GROMACS, which this image no longer installs: build VERSION 0.0.9 or later" >&2 && \
        exit 1; \
    fi

# Define environment variables
ARG DB_SERVER
ARG DB_PORT
ARG DB_NAME
ARG DB_AUTHSOURCE
ARG DB_AUTH_USER
ARG DB_AUTH_PASSWORD

# Create .env file with environment variables
RUN echo "DB_SERVER=${DB_SERVER}" > /app/MDDB-loader/.env && \
    echo "DB_PORT=${DB_PORT}" >> /app/MDDB-loader/.env && \
    echo "DB_NAME=${DB_NAME}" >> /app/MDDB-loader/.env && \
    echo "DB_AUTHSOURCE=${DB_AUTHSOURCE}" >> /app/MDDB-loader/.env && \
    echo "DB_AUTH_USER=${DB_AUTH_USER}" >> /app/MDDB-loader/.env && \
    echo "DB_AUTH_PASSWORD=${DB_AUTH_PASSWORD}" >> /app/MDDB-loader/.env

# Change working directory to /app/MDDB-loader
WORKDIR /app/MDDB-loader

# Install loader
RUN npm install

# Change working directory to /app
WORKDIR /app

# Create the entrypoint script
RUN echo '#!/bin/bash' > entrypoint.sh && \
    echo 'node /app/MDDB-loader/index.js "$@"' >> entrypoint.sh && \
    chmod +x entrypoint.sh

# Set the entrypoint script as the entrypoint
ENTRYPOINT ["/app/entrypoint.sh"]