# Agromelio

Digital twin for agricultural fields · Business analysis case study

| | |
| --- | --- |
| Project | Geographic information system for precision agriculture |
| Institution | Saint Petersburg State University |
| Role | Analyst |
| Team | Analysts, software developers, project manager and UX/UI designer |

## Overview

Agromelio is a web application for managing agricultural fields. It combines an interactive map with field records and weather data, allowing users to work with this information in one place.

The project was developed by a student team at SPbU. Its intended users include farmers, agronomists and agricultural enterprises.

## Business analysis

The business side of the project focused on how agricultural enterprises could use the platform in their daily operations and where it could offer value compared with existing solutions.

The team's analytical work included:

- Research into the precision agriculture market and competing products.
- Identification of target users and their needs.
- Assessment of potential use cases and product positioning.

These areas describe the team's analytical work; individual deliverables are not specified.

Further details: [Business analysis](docs/business-analysis.md).

## Project repositories

The application is split into a frontend, an API gateway and several backend services. The original source code is available in the [citec-spbu](https://github.com/citec-spbu) organization.

| Component | Repository |
| --- | --- |
| Web interface and field map | [agro-agromelio-frontend](https://github.com/citec-spbu/agro-agromelio-frontend) |
| Frontend integration | [agro-frontend-to-backend](https://github.com/citec-spbu/agro-frontend-to-backend) |
| API gateway | [agro-api-gateway](https://github.com/citec-spbu/agro-api-gateway) |
| Field management | [agro-fields-service](https://github.com/citec-spbu/agro-fields-service) |
| Weather data | [agro-meteo-service](https://github.com/citec-spbu/agro-meteo-service) |
| Authentication | [agro-auth-service](https://github.com/citec-spbu/agro-auth-service) |
| User profiles | [agro-profiles-service](https://github.com/citec-spbu/agro-profiles-service) |
| Message broker | [kafka](https://github.com/citec-spbu/kafka) |
| Project materials | [agro-artefacts](https://github.com/citec-spbu/agro-artefacts) |

---

This repository documents the analytical side of the team project. The software itself is maintained separately in the repositories listed above.
