# bank-infra

Infraestructura Docker del proyecto bancario. Contiene los servicios de soporte
que consumen los microservicios: MongoDB, Kafka, Redis y Kafka UI.

## Servicios

| Servicio | Imagen | Puerto host | Description |
|---|---|---:|---|
| MongoDB 7.0 (replica set `rs0`) | `mongo:7.0` | `27018` | Base de datos de los microservicios |
| Kafka (KRaft, sin Zookeeper) | `apache/kafka:3.9.0` | `9092` | Mensajeria event-driven |
| Kafka UI | `provectuslabs/kafka-ui:latest` | `8090` | Consola web de Kafka |
| Redis 7.4 | `redis:7.4-alpine` | `6379` | Cache de los servicios |

Todos los puertos se publican en `127.0.0.1` y comparten la red `bank-network`.

## Uso

```bash
docker compose up -d
docker compose ps
docker compose logs -f kafka
docker compose down            # detiene y conserva volumenes
docker compose down -v         # detiene y borra volumenes
```

## Cadenas de conexion

```text
MongoDB : mongodb://127.0.0.1:27018/<database>?replicaSet=rs0&directConnection=true
Kafka   : localhost:9092
Redis   : redis://localhost:6379
Kafka UI: http://localhost:8090
```

La URI de MongoDB usa `replicaSet=rs0` para habilitar transacciones
(necesarias para las transferencias entre wallets de Yanki).

## Notas

- MongoDB se inicializa como replica set de un nodo mediante el contenedor
  `mongodb-init`. Su unico miembro se anuncia como `localhost:27018` porque los
  microservicios se ejecutan en el host.
- Kafka corre en modo **KRaft** (sin Zookeeper). Los topics se crean
  automaticamente (`KAFKA_AUTO_CREATE_TOPICS_ENABLE=true`).
- Redis se usa **solo como cache**; su persistencia es opcional (`appendonly`).
