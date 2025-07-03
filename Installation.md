# Installation

## Pre-requisities

You **MUST** have [Git](https://git-scm.com/), [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.

## Cloning

Clone the repository using `git`:

```bash
git clone https://github.com/mertimran/docker-strike
```

## Building and Running

Copy the example environment file and edit if needed:

```bash
cp .env.example .env
```

Build the images:

```bash
docker-compose build
```

Start the container (`-d` is for daemonization):

```bash
docker-compose up -d
```
