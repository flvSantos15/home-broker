# Home Broker

[Read in English](README.md) · [Como rodar o projeto](docs/RUNNING.md)

O Home Broker é um simulador de negociação de ações desenvolvido durante a Imersão Full Cycle 21. O objetivo foi aprender como funcionam uma interface de negociação, uma API HTTP e um motor de casamento de ordens, além de ganhar experiência prática com arquitetura orientada a eventos, persistência e atualizações em tempo real.

Na interface, você pode consultar ativos, carteiras e gráficos de preços e enviar ordens de compra e venda. O serviço Go implementa um livro de ofertas em memória e casa ordens compatíveis.

![Visão animada da interface, da API, do broker de mensagens e do motor de negociação](docs/home-broker-overview.gif)

## Estrutura de pastas

| Pasta | Responsabilidade |
| --- | --- |
| [`web-nextjs/`](web-nextjs/) | Interface em Next.js e React para carteiras, ativos, gráficos e ordens. |
| [`home-broker-api/`](home-broker-api/) | API HTTP em NestJS, persistência no MongoDB, gateways Socket.IO e integração com Kafka. |
| [`service-go/`](service-go/) | Motor de casamento de ordens em Go. O ponto de entrada fica em `cmd/trade/`, o livro e as regras em `internal/market/` e os adaptadores Kafka em `internal/infra/kafka/`. |
| [`kafka/`](kafka/) | Configuração Docker Compose do Kafka, ZooKeeper e Confluent Control Center. |
| [`docs/`](docs/) | Guia de execução local e visão animada do projeto. |

## Tecnologias

| Tecnologia | Papel |
| --- | --- |
| Next.js, React, TypeScript | Renderizam a interface e a conectam à API. O NestJS também usa TypeScript. |
| Tailwind CSS, Flowbite React | Estilizam a interface e fornecem componentes visuais. |
| Zustand, Lightweight Charts | Gerenciam o estado no navegador e exibem o histórico de preços. |
| NestJS, Node.js | Servem os endpoints de ativos, carteiras e ordens e executam a CLI de simulação. |
| MongoDB, Mongoose | Armazenam ativos, histórico de preços, carteiras, ordens e negociações. |
| Socket.IO | Envia atualizações de preços e ordens da API aos navegadores conectados. |
| Go | Executa o livro de ofertas em memória com goroutines e canais. |
| Kafka, ZooKeeper, Confluent Control Center | Transportam mensagens de ordens, coordenam o broker e permitem inspecionar tópicos. |
| Docker Compose | Sobe a infraestrutura local e o contêiner de desenvolvimento Go. |

A integração Kafka da API usa os tópicos `input` e `output`. O motor Go usa `orders` e `processed_orders`. O guia de execução explica o que pode ser verificado com a configuração atual.

[Imersão Full Cycle](https://imersao.fullcycle.com.br/)
