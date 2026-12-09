# Como rodar o Home Broker

[README em português](../README.pt-BR.md) · [English README](../README.md)

## Pré-requisitos

- Docker com o subcomando `docker compose` e suporte a `include`.
- Node.js e npm na máquina. As imagens de desenvolvimento do repositório usam Node.js 23.6.1.
- Portas locais `3000`, `3001`, `9092`, `9094` e `27017` livres. O Control Center opcional usa `9021`.
- Resolução de `host.docker.internal` para a máquina que publica a porta `9094` do Kafka. Se a máquina que executa o Node.js não resolver esse nome, adicione `127.0.0.1 host.docker.internal` ao arquivo de hosts para uma instalação local.

## 1. Suba a infraestrutura

Na raiz do repositório:

```bash
docker compose up -d mongo kafka
docker compose logs -f mongo kafka
```

O Compose também inicia o ZooKeeper. Aguarde o Kafka ficar disponível (o serviço tem uma espera inicial de 30 segundos) e o MongoDB inicializar o replica set e o usuário local. Use `Ctrl+C` para sair dos logs.

## 2. Inicie a API e a interface

Execute a API e o Next.js na máquina, pois ambos usam endereços `localhost` para alcançar suas dependências. A partir da raiz do repositório, abra um terminal para cada aplicação.

API em `http://localhost:3000`:

```bash
cd home-broker-api
npm ci
npm run start:dev
```

Interface em `http://localhost:3001`:

```bash
cd web-nextjs
npm ci
npm run dev
```

## 3. Crie dados de exemplo

Use as requisições de [`api.http`](../home-broker-api/api.http) para cadastrar um ativo, criar uma carteira e adicionar o ativo à carteira. Para incluir uma cotação no histórico, use o símbolo cadastrado na rota `POST /assets/<símbolo>/dailies`. Abra a interface e selecione a carteira criada. Você também pode conferir os dados com:

```bash
curl --fail http://localhost:3000/assets
curl --fail http://localhost:3000/wallets
```

Opcionalmente, em outro terminal dentro de `home-broker-api/`, rode `npm run image:server` para disponibilizar as imagens em `http://localhost:9000`.

## 4. Inicie o motor Go

Na raiz, com o Kafka disponível:

```bash
docker compose up -d golang
docker compose exec golang go run ./cmd/trade
```

Para inspecionar os tópicos no navegador, inicie o Control Center com `docker compose up -d control-center` e acesse `http://localhost:9021`.

A API registra as ordens e publica em `input`. O consumidor separado do NestJS em `src/_cmd/kafka.cmd.ts` tem um handler para `output`. O motor Go escuta `orders` e publica em `processed_orders`. Com essa configuração, é possível validar o cadastro pela interface e acompanhar o motor separadamente. O processamento de uma ordem da interface pelo motor e o retorno do resultado à API exigem alinhar os tópicos e os contratos das mensagens.

## Encerrar

Pare os processos Node.js e Go com `Ctrl+C`. Na raiz do repositório:

```bash
docker compose stop
```
