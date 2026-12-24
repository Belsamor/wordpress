# wordpress

## Table of Contents

- [Description](#description)
- [Prerequisites](#prerequisites)
- [Quickstart](#quickstart)
- [Usage](#usage)

## Description

This repository contains the means to create a fully functioning WordPress site using containerization. The data is persistent so the container can be rebuilt anytime when needed and automatically recovers from crashes. It is intended for educational purposes.

## Prerequisites

Docker Engine needs to be installed and running

## Quickstart

1. Clone the repository

```bash
git clone https://github.com/Belsamor/wordpress.git
```

2. Copy the 'example.env' file as '.env' and adjust it. 'EULA' must be set to 'true' for the server to be able to run

```bash
cp example.env .env
```

3. Build and start the container

```bash
docker compose up -d --build
```

The server is now up and running. You can connect to it via (Your IP):8080

## Usage

In the '.env' file you can change the 'HOST_PORT', 'DB_USER', 'DB_PASSWORD', 'DB_NAME' to use your own port and user credential configuration.

