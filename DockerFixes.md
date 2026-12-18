# Docker Setup Troubleshooting

This note records the Docker build failures, diagnostic tests, and the change that fixed the API image build for this environment.

## Setup Context

The backend uses SQLite, not PostgreSQL. SQLite is a file used by the Flask API, so Compose does not need a separate database service. The database is persisted under `Server/data` and mounted into the API container at `/app/data`.

## Attempts and Findings

### 1. Initial API image build

Command:

```bash
docker compose up --build
```

The frontend image built, but the API image failed during `pip install -r requirements.txt`. Pip repeatedly timed out connecting to `pypi.org`, then reported:

```text
Could not find a version that satisfies the requirement attrs==26.1.0
No matching distribution found for attrs==26.1.0
```

That message was misleading: pip could not retrieve package-index data, so it did not establish that the pinned version was unavailable.

### 2. Reduced runtime requirements and increased retries

The API image was changed to install only Flask, Flask-Cors, and Gunicorn from `Server/requirements-docker.txt`, with a longer timeout and more retries:

```dockerfile
RUN pip install --no-cache-dir --timeout=100 --retries=5 -r requirements-docker.txt
```

This reduced unnecessary development and test dependencies, but the build still failed. The error changed to TLS EOF/timeouts while requesting Flask from PyPI. Retries did not resolve it.

### 3. Checked proxy, firewall, and Docker networking

Commands included:

```bash
env | cut -d= -f1 | grep -i proxy
docker info | grep -i -A2 proxy
sudo ufw status verbose
sudo nft list ruleset | grep -nEi -C 3 'hook output|hook forward|policy drop|drop|reject|docker|dport 443'
```

No proxy environment variables were set, UFW was inactive, and the inspected nftables rules did not show an outbound HTTPS block. Docker's `EnableUserlandProxy` setting is for container port forwarding; it is not an HTTP proxy.

Host-networked Python requests to PyPI timed out as well, so switching the API build to host networking was not a fix. That Compose override was removed. A host IPv6 request also failed, but that alone was not diagnostic because IPv6 may not be available on the network.

### 4. Compared container clients and TLS versions

A curl-based container successfully completed TLS and received HTTP 200 from PyPI:

```bash
docker run --rm --network host curlimages/curl:8.12.1 \
  -4 -Iv --connect-timeout 10 https://pypi.org/simple/flask/
```

Python HTTPS worked on the host but failed in the original `python:3.12-slim` image. The reported TLS stacks were:

```text
Host Python:     OpenSSL 3.0.13
python:3.12-slim: OpenSSL 3.5.9
```

The official Bookworm-based image was then tested on Docker's default network:

```bash
docker run --rm python:3.12-slim-bookworm python -c \
  "import ssl,urllib.request; print(ssl.OPENSSL_VERSION); print(urllib.request.urlopen('https://pypi.org/simple/flask/', timeout=10).status)"
```

It reported OpenSSL 3.0.22 and returned HTTP 200. This isolated the failure to the Python/OpenSSL combination in the original image, rather than a general Docker network block.

## Final Fix

The API Dockerfile now uses the official Bookworm-based Python image:

```dockerfile
FROM python:3.12-slim-bookworm
```

The runtime-only requirements file and longer pip timeout/retry settings were kept. The API image then built successfully:

```bash
docker compose build api
```

The successful build completed the dependency installation and produced `book-management-system-api`.

## Start and Verify

From the repository root, start the services:

```bash
docker compose up --build -d
```

Check the API health endpoint:

```bash
curl http://localhost:5001/health
```

The health check completed successfully after the image change. Open the frontend at <http://localhost:8080>.

To follow service logs:

```bash
docker compose logs -f
```

To stop the services without deleting the SQLite data:

```bash
docker compose down
```

A local wheelhouse was considered as a fallback but was not needed after switching the Python base image.
