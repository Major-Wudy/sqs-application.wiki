# Anwendungsstruktur
root

├── src

│   ├── application

│   │   ├── models

│   │   │   ├── activity

│   │   │   │   └── activity_type.py

│   │   │   ├── electricity

│   │   │   │   ├── electricity.py

│   │   │   │   └── electricity_unit.py

│   │   │   ├── carbon 

│   │   │   │   └── score.py

│   │   │   ├── distance

│   │   │   │   └── distance_unit.py   

│   │   │   ├── flight

│   │   │   │   ├── flight.py

│   │   │   │   ├── iata_airport.py

│   │   │   │   ├── cabin_class.py

│   │   │   │   └── leg.py

│   │   │   ├── fuel

│   │   │   │   ├── fuel_combustion.py
│   │   │   │   └── fue_source_type.py
│   │   │   ├── shipping
│   │   │   │   ├── shipping.py
│   │   │   │   └── transport.py
│   │   │   ├── weights
│   │   │   │   └── weight_unit.py
│   │   ├── services
│   │   │   ├── domain
│   │   │   │   ├── electricity_service.py
│   │   │   │   ├── distance_unit_service.py
│   │   │   │   ├── weight_unit_service.py
│   │   │   │   ├── transport_service.py
│   │   │   │   ├── shipping_service.py
│   │   │   │   ├── fuel_combustion_service.py
│   │   │   │   ├── flight_service.py
│   │   │   │   └── carbon_service.py
│   │   │   ├── domain_interface
│   │   │   │   └── domain_service_interface.py
│   │   │   ├── infrastructure
│   │   │   │   ├── api_service.py
│   │   │   │   ├── carbon_interface_service.py
│   │   │   │   ├── estimates_service.py
│   │   │   │   └── database_service.py
│   │   │   └── infrastructure_interface
│   │   │   │   └── databse_service_interface.py
│   │   ├── api_urls.py
│   │   └── api.py
│   ├── carbonscore
│   │   └── migrations
│   └── Dockerfile
└── docker-compose.yaml