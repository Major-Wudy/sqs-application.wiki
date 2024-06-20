# Repository
- [Übersicht](https://github.com/Major-Wudy/sqs-application)
- [Wiki](https://github.com/Major-Wudy/sqs-application/wiki)
# Arc42 Dokumentation
- [Readme](https://github.com/Major-Wudy/sqs-application?tab=readme-ov-file#einf%C3%BChrung-und-ziele)

# Code
- [Anwendungscode](https://github.com/Major-Wudy/sqs-application/tree/main/src/application)
- [Models](https://github.com/Major-Wudy/sqs-application/tree/main/src/application/models)
- [Services](https://github.com/Major-Wudy/sqs-application/tree/main/src/application/services)

# Qualitätsziele und Attribute
- [Ziele](https://github.com/Major-Wudy/sqs-application?tab=readme-ov-file#qualit%C3%A4tsziele)
- [Lösungsstrategie](https://github.com/Major-Wudy/sqs-application?tab=readme-ov-file#l%C3%B6sungsstrategie)
- [Anforderungen](https://github.com/Major-Wudy/sqs-application?tab=readme-ov-file#qualit%C3%A4tsanforderungen)

# Implementierte Tests
## Testfiles
- [Restassured like Tests](https://github.com/Major-Wudy/sqs-application/blob/main/src/application/api_tests.py)
- [Unittests](https://github.com/Major-Wudy/sqs-application/blob/main/src/application/tests.py)
- [ArchUnit Tests](https://github.com/Major-Wudy/sqs-application/blob/main/src/.importlinter)
- [Load Performance Testing](https://github.com/Major-Wudy/sqs-application/blob/main/locustfile.py)

## Test Setup
- [Setup](https://github.com/Major-Wudy/sqs-application/wiki/Test-Setup)
- [ATDD](https://github.com/Major-Wudy/sqs-application/wiki/ATDD)
- [Wiremock 3rd Party API](https://github.com/Major-Wudy/sqs-application/wiki/Wiremock)

# Implementierte Automatisierungen
## Github Actions
### Docker Build and Test Action
- [Link zur Action](https://github.com/Major-Wudy/sqs-application/actions/workflows/docker.yml)
- [Workflow File](https://github.com/Major-Wudy/sqs-application/blob/main/.github/workflows/docker.yml)
### Load Performance Test Action 
#### 100 User
- [Link zur Action 100 Users](https://github.com/Major-Wudy/sqs-application/actions/workflows/load_performance_test_100.yml)
- [Workflow File 100 Users](https://github.com/Major-Wudy/sqs-application/blob/main/.github/workflows/load_performance_test_100.yml)
#### 200 User
- [Link zur Action 200 Users](https://github.com/Major-Wudy/sqs-application/actions/workflows/load_performance_test_200.yml)
- [Workflow File 200 Users](https://github.com/Major-Wudy/sqs-application/blob/main/.github/workflows/load_performance_test_200.yml)
#### 500 User
- [Link zur Action 500 Users](https://github.com/Major-Wudy/sqs-application/actions/workflows/load_performace_test_500.yml)
- [Workflow File 500 Users](https://github.com/Major-Wudy/sqs-application/blob/main/.github/workflows/load_performace_test_500.yml)
### Dependabot Action
- [Link zur Action](https://github.com/Major-Wudy/sqs-application/actions/workflows/dependabot/dependabot-updates)
- [Link zum Wiki Eintrag](https://github.com/Major-Wudy/sqs-application/wiki/Dependency-Checks)

# Qualitäts-Metriken
## Statische Analysen
- [SonarQube](https://github.com/Major-Wudy/sqs-application/wiki/Statische-Analysen)
## Load Performance
- [Locust](https://github.com/Major-Wudy/sqs-application/wiki/Locust)
## IaC
- [Docker Container](https://github.com/Major-Wudy/sqs-application/wiki/Infrastructure-as-code-(Iac)-mit-Docker)