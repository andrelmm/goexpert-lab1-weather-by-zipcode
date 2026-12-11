# Weather by ZIP Code

![Go](https://img.shields.io/badge/Go-1.21-00ADD8?logo=go&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white) ![Cloud Run](https://img.shields.io/badge/Google_Cloud_Run-deploy-4285F4?logo=googlecloud&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A small Go HTTP service that receives a Brazilian ZIP code (CEP), resolves the city through the [ViaCEP](https://viacep.com.br/) API and returns the current temperature for that city in Celsius, Fahrenheit and Kelvin using [WeatherAPI](https://www.weatherapi.com/). Lab 1 of the Go Expert course by Full Cycle, built to be deployed on Google Cloud Run.

## Features

- `GET /weather?zip=<cep>` returns the current temperature in Celsius, Fahrenheit and Kelvin
- Validates the ZIP code length (must be exactly 8 characters) and returns `422` otherwise
- Returns `404` when ViaCEP cannot find the ZIP code
- Temperature conversion: `F = C * 1.8 + 32`, `K = C + 273.15`
- Multi-stage Docker build producing a `scratch` image, suitable for Cloud Run

## Tech Stack

- Go 1.21 (standard library only, no external dependencies)
- ViaCEP API (ZIP code lookup) and WeatherAPI (current weather)
- Docker / Docker Compose
- Google Cloud Run (deployment target)

## Architecture

Single binary (`main.go`) with one HTTP handler:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service (:8080)
    participant V as ViaCEP
    participant W as WeatherAPI
    C->>S: GET /weather?zip=01001000
    S->>V: GET /ws/{zip}/json/
    V-->>S: { "localidade": "São Paulo", ... }
    S->>W: GET /v1/current.json?q=São Paulo
    W-->>S: { "current": { "temp_c": 25.3 } }
    S-->>C: { "temp_C": 25.3, "temp_F": 77.54, "temp_K": 298.45 }
```

## Getting Started

### Prerequisites

- Docker and Docker Compose, or
- Go 1.21+

### Configuration

No environment variables are required. The HTTP port (`8080`) and the ViaCEP/WeatherAPI endpoints are defined in `main.go`.

### Running

With Docker Compose:

```bash
docker compose up --build -d
```

Locally with Go:

```bash
go run .
```

The service listens on `http://localhost:8080`.

### Running tests

The unit tests replace ViaCEP and WeatherAPI with `httptest` servers, so no network access is needed:

```bash
go test ./...
```

## Usage

| Method | Path | Query | Description |
|---|---|---|---|
| `GET` | `/weather` | `zip` (8-character CEP) | Current temperature for the city of the given CEP |

Responses:

| Status | Body | When |
|---|---|---|
| `200` | `{"temp_C":25.3,"temp_F":77.54,"temp_K":298.45}` | Success |
| `422` | `invalid zipcode` | `zip` is not exactly 8 characters long |
| `404` | `can not find zipcode` | ViaCEP did not find the CEP (or the lookup failed) |
| `404` | `can not find weather information` | The WeatherAPI request failed |

Example:

```bash
curl "http://localhost:8080/weather?zip=78175000"
```

```json
{"temp_C":25.3,"temp_F":77.53999999999999,"temp_K":298.45}
```

### Deployment

The service was deployed to Google Cloud Run as part of the challenge using the provided `Dockerfile`. That deployment is no longer active.

## Project Structure

```text
.
├── main.go             # HTTP server, ViaCEP/WeatherAPI clients, temperature conversion
├── main_test.go        # Unit tests (location lookup, weather lookup, conversion)
├── Dockerfile          # Multi-stage build (golang:1.21 -> scratch)
├── docker-compose.yml  # Runs the service on port 8080
└── go.mod
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
