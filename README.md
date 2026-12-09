# Home Broker

[Leia em português](README.pt-BR.md) · [Run locally](docs/RUNNING.md)

Home Broker is a stock-trading simulator built during Full Cycle Immersion 21. The project was built to learn how a trading interface, an HTTP API, and a matching engine work, and to gain hands-on experience with event-driven architecture, persistence, and real-time updates.

The web app lets you explore assets, view wallets and price charts, and submit buy and sell orders. The Go service models an order book and matches compatible orders in memory.

![Animated overview of the web app, API, message broker, and matching engine](docs/home-broker-overview.gif)

## Project structure

| Directory | Responsibility |
| --- | --- |
| [`web-nextjs/`](web-nextjs/) | Next.js and React interface for wallets, assets, charts, and orders. |
| [`home-broker-api/`](home-broker-api/) | NestJS HTTP API, MongoDB persistence, Socket.IO gateways, and Kafka integration. |
| [`service-go/`](service-go/) | Go matching engine. The entry point is in `cmd/trade/`, the order book and matching rules are in `internal/market/`, and the broker adapters are in `internal/infra/kafka/`. |
| [`kafka/`](kafka/) | Docker Compose configuration for Kafka, ZooKeeper, and Confluent Control Center. |
| [`docs/`](docs/) | Local setup guide and animated project overview. |

## Technologies

| Technology | Role |
| --- | --- |
| Next.js, React, TypeScript | Render the web app and connect it to the API. NestJS also uses TypeScript. |
| Tailwind CSS, Flowbite React | Style the interface and provide UI components. |
| Zustand, Lightweight Charts | Manage client-side state and display price history. |
| NestJS, Node.js | Serve the assets, wallets, and orders endpoints and run the simulation CLI. |
| MongoDB, Mongoose | Store assets, price history, wallets, orders, and trades. |
| Socket.IO | Push price and order updates from the API to connected browsers. |
| Go | Run the in-memory order book using goroutines and channels. |
| Kafka, ZooKeeper, Confluent Control Center | Transport order messages, coordinate the broker, and inspect topics. |
| Docker Compose | Start the local infrastructure and the Go development container. |

The API’s Kafka integration uses `input` and `output`. The Go engine uses `orders` and `processed_orders`. The setup guide explains what you can verify with the current configuration.

