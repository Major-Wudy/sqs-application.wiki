Diese Anwendung und das Wiki habe ich im Rahmen der Vorlesung Softwarequalitätssicherung entwickelt und geschrieben. In dieser Vorlesung des Masterstudiums habe ich bestimmte Vorgaben zur Erstellung qualitativ hochwertiger Software erhalten. Diese Vorgaben galt es in einer kleine Anwendung umzusetzen. Ziel war es dabei, dass die Qualität nachweisbar ist.

Die Anwendung sollte an sich aus einem kleinen Kern bestehen, der mit einer Datenbank interagiert und eine 3rd Party API anspricht. Dabei soll die Anwendung selbst eine API zur Verfügung stellen und eine Oberfläche zum Testen für einen Admin zur Verfügung stellen. 

Qualitätsziele sind beispielsweise:
- 0 Violations mit einem statische Code Analyse Tool
- 80% Code Coverage
- Security Checks
- Dependency Checks
- Infrastructure as Code
- Acceptance Test Driven Design (ATDD)
- Load Performance Test
- Unit Tests
- API Mocking
- Testcontainers
- etc.