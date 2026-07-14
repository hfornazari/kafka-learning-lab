# Sprint 0.1 - Kafka Learning Lab Infrastructure

## 1. Objetivo

A Sprint 0.1 tem como objetivo refatorar a infraestrutura inicial do Kafka Learning Lab, criando uma base Docker Compose preparada para evolução do laboratório. 
o kafka 4.0.0 em modo Kraft - não utiliza mais os modelos legados com  

Nesta etapa foram realizados:

* Padronização da estrutura de infraestrutura;
* Parametrização através de arquivo `.env`;
* Configuração do Kafka 4.0 em modo KRaft;
* Configuração de listeners internos e externos;
* Inclusão das ferramentas de apoio:

  * Kafka UI;
  * PostgreSQL;
  * pgAdmin;
  * Mailpit;
* Preparação da arquitetura para futuras aplicações Spring Boot e migração para Kubernetes.

---

# 2. Contexto

Durante a Sprint 0 inicial, o Kafka estava configurado com:

```properties
KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092
```

Essa configuração causava problemas de comunicação entre containers.

O Kafka UI conseguia iniciar, porém recebia do broker Kafka o endereço:

```text
localhost:9092
```

Como cada container possui seu próprio ambiente de rede, o `localhost` dentro do container Kafka UI apontava para ele mesmo, impossibilitando a comunicação com o broker.

---

# 3. Decisão Arquitetural

Foi adotado o padrão de múltiplos listeners Kafka:

| Listener   | Uso                                 | Endereço        |
| ---------- | ----------------------------------- | --------------- |
| INTERNAL   | Comunicação entre containers Docker | kafka:9092      |
| EXTERNAL   | Clientes externos ao Docker         | localhost:29092 |
| CONTROLLER | Comunicação interna KRaft           | kafka:9093      |

---

# 4. Arquitetura da Solução

```mermaid
flowchart TB

    subgraph HOST[Ambiente Windows]
        
        IDE[IntelliJ / Aplicações Java]
        CLI[Kafka CLI]

    end


    subgraph DOCKER[Docker Network kafka-net]

        UI[Kafka UI]

        KAFKA[Kafka 4.0<br/>KRaft Mode]

        PG[(PostgreSQL 17)]

        PGA[pgAdmin]

        MAIL[Mailpit]

    end


    IDE -->|localhost:29092| KAFKA

    CLI -->|localhost:29092| KAFKA


    UI -->|kafka:9092| KAFKA

    KAFKA -->|Controller<br/>kafka:9093| KAFKA


    PGA -->|postgres:5432| PG


    MAIL --> SMTP[SMTP Test Service<br/>1025]
```

---

# 5. Comunicação dos Serviços

## Comunicação Interna Docker

Serviços dentro da rede:

```text
kafka-learning-lab_kafka-net
```

utilizam resolução DNS através do nome do serviço.

Exemplo:

```text
Kafka UI
    |
    |
kafka:9092
    |
Kafka Broker
```

---

## Comunicação Externa

Aplicações executando no Windows utilizam a porta publicada:

```text
localhost:29092
```

Exemplo:

```text
Spring Boot Application

        |

localhost:29092

        |

Kafka Broker
```

---

# 6. Componentes da Infraestrutura

## Kafka

Tecnologia:

* Apache Kafka 4.0
* KRaft Mode
* Single Node Cluster

Responsabilidades:

* Armazenamento de eventos;
* Gerenciamento de tópicos;
* Comunicação Producer/Consumer.

---

## Kafka UI

Interface web para:

* visualizar brokers;
* criar tópicos;
* acompanhar mensagens;
* analisar consumer groups.

Acesso:

```text
http://localhost:8080
```

---

## PostgreSQL

Banco relacional utilizado para:

* exemplos de integração;
* testes com Kafka Connect;
* persistência de dados de aplicações futuras.

Acesso:

```text
localhost:5432
```

---

## pgAdmin

Interface administrativa PostgreSQL.

Acesso:

```text
http://localhost:5050
```

---

## Mailpit

Servidor SMTP para testes.

Acesso:

```text
http://localhost:8025
```

---

# 7. Estrutura de Configuração

A configuração foi separada em:

```
infrastructure/docker/

├── compose.yml
├── .env
├── .env.example
└── volumes/
```

Responsabilidades:

## compose.yml

Define:

* serviços;
* redes;
* volumes;
* dependências.

## .env

Define:

* portas;
* credenciais;
* parâmetros de ambiente.

---

# 8. Validações Realizadas

## Containers ativos

Comando:

```bash
docker ps
```

Resultado esperado:

```
kafka
kafka-ui
postgres
pgadmin
mailpit
```

---

## Validação do Compose

Comando:

```bash
docker compose config
```

Objetivo:

* validar sintaxe YAML;
* expandir variáveis;
* confirmar configuração final.

---

## Validação Kafka

Comando:

```bash
docker exec -it kafka bash
```

Teste:

```bash
/opt/kafka/bin/kafka-topics.sh \
 --bootstrap-server kafka:9092 \
 --list
```

---

# 9. Problemas Encontrados

## Problema

Kafka UI não conseguia conectar ao broker.

Mensagem:

```
Connection to node 1 (localhost/127.0.0.1:9092)
could not be established
```

## Causa

`advertised.listeners` apontava para:

```
localhost:9092
```

## Solução

Implementação de listeners separados:

```
INTERNAL://kafka:9092

EXTERNAL://localhost:29092
```

---

# 10. Próximas Sprints

## Sprint 1

Objetivo:

Criar o primeiro fluxo Kafka completo:

```
Producer

   |

orders.v1

   |

Consumer
```

Conteúdos:

* criação de tópicos;
* publicação de mensagens;
* consumo;
* offsets;
* consumer groups.

---

# Status

Sprint 0.1 - Infrastructure Refactoring

Status:

✅ Concluída

Data:

2026-07-14 - agora o windows pode acessar 2092 do kafka e serviços kafka:9092 (desde que stejam na mesma rede)

```
```
