# Vela-Server

## Overview

Vela-Server is the C++ backend that collects test results and orchestrates runs, with gRPC and REST APIs and a PostgreSQL database. It runs on x86 Linux, normally in Docker.

## How it fits

![How Vela-Server fits in](docs/diagrams/system.drawio.svg)

Vela-Client sends results to it over gRPC, and Vela-Dashboard uses its REST API. It generates code from the protos in Vela-HAL.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
