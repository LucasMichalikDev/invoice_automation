# Invoice Automation API

This project focuses on demonstration the use of an API to automate the upload, storaging and processing of invoices in text-based PDFs.

## Features
### Invoice Automation
- REST-API for upload of invoices
- text extraction of text-based PDFs
- automated extraction of important invoice data
- categorisation of invoices
- storaging the details of uploaded invoices in SQLite database
- containerized with docker
- automated tests with pytest

### Monitoring
- Metric collection by Prometheus
- Grafana dashboards for visualization 
- monitoring of request rate and response time
- automatic Grafana provisioning for datasource and dashboard
- Docker compose for coordinating containers (api, grafana, prometheus)


## Technologies
- python
- FastAPI
- PyMuPDF
- pytest
- Docker
- Docker Compose
- SQLite
- Prometheus
- Grafana


## Installation
1. Make sure you have installed Docker, Docker Compose and Git
2. Clone this Repository: 
    git clone https://github.com/LucasMichalikDev/invoice_automation.git
3. Build and start services in project root:
    docker compose up -d --build
4. Stop services with:
    docker compose down


## Services / Container
- Invoice API: REST-API for invoice uploads, storage and more
- Prometheus: collecting metrics of Invoice API
- Grafana: Visualizes metrics from Prometheus

## Access of services
| Service | URL | Description |
|-------------|-------------|-------------|
| Swagger Interface | http://localhost:8000/docs | Access to the Invoice API | 
| Prometheus Metrics | http://localhost:8000/metrics | Exposure of metrics for Prometheus | 
| Prometheus | http://localhost:9090 | Collecting metrics and making them accessable | 
| Grafana | http://localhost:3000 | monitoring dashboards, use username/password "admin"| 

## Grafana Dashboard
![Grafana Dashboard](docs/GrafanaDashboardScreenshot.png)


## Invoice API Endpoints
| Method | Endpoint | Description | Return Value |
|-------------|-------------|-------------|-------------|
| POST | /invoices | Upload invoice | Generated ID, Filename, extracted invoice Data |
| DELETE | /invoices/{id} | Delete invoice by ID| confirmation message |
| GET | /invoices | Get all invoices | Invoice Data (of all invoices) |
| GET | /invoices/{id} | Get invoice by ID| Invoice Data |

## Improvement Ideas
- Adding AI-based data extraction (for image based PDFs)
- Extraction of data in different languages (currently only in German)
- Cloud deployment
- automatic alerts for API error
- Improving validation and categorization rules of Invoice Application
- Adding API fuctionalities like: get average/mean cost, delete latest, get total cost


## by Lucas Michalik
