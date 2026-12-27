# Getting started

## Prerequisites

- Docker, usable without sudo (`make docker-install` checks this)
- GNU Make
- `Vela-HAL` checked out beside this repository
- PostgreSQL 15+ (provided by the Compose file)

## Build

```sh
make setup
make build
```

## Run

Copy `.env.example` to `.env`, set the database password and session secret, then:

```sh
docker compose -f docker/docker-compose.yml up --build
```

## Test

```sh
make test
```

## Troubleshooting

- See the Troubleshooting section of [docker/README.md](../docker/README.md) for buildx, gRPC plugin, ccache and permission problems.
- The older overview shows gRPC port 9090; the code and `.env.example` use 50051.
