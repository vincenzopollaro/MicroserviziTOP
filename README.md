# MicroserviziTOP
Gestionale Magazzino con Microservizi Dockerizzati

Descrizione:
Questo progetto simula un gestionale di magazzino basato su architettura a microservizi, con container Docker per ciascun servizio. Permette di gestire prodotti e clienti e include un sistema di autenticazione con ruoli: admin e user.

Tecnologie principali:

Spring Boot – sviluppo dei microservizi

MySQL – database relazionale

Docker & Docker Compose – containerizzazione e orchestrazione dei servizi

Funzionalità:

CRUD completo per prodotti e clienti

Login e gestione ruoli (admin e user)

Comunicazione tra microservizi tramite REST API

Containerizzazione per deploy rapido e isolato

Obiettivo del progetto:
Simulare un gestionale modulare e scalabile, pronto per essere esteso o integrato in scenari reali di gestione magazzino.

Come avviare il progetto:

Clonare il repository

Avviare i container con:

docker-compose up --build

Accedere ai servizi tramite le API o l’interfaccia web (se prevista)
