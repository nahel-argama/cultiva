# Cultiva

Plataforma web B2B desenvolvida como Projeto Integrador (PI) para conectar pequenos produtores rurais diretamente a varejistas.

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como clonar](#como-clonar)
- [Ordem para rodar localmente](#ordem-para-rodar-localmente)

## Sobre o projeto

O Cultiva reduz a dependência de intermediários na comercialização agrícola. Produtores cadastram ofertas de produtos e previsões de safra com apoio de preços de referência da CONAB, enquanto varejistas buscam ofertas por proximidade, registram listas de desejos, fecham compras e acompanham entregas.

## Estrutura do repositório

Este repositório principal reúne os módulos do sistema como submódulos Git e a documentação do projeto:

- `frontend/` — interface web em Vue 3 e Vite ([README do frontend](https://github.com/nahel-argama/cultiva-frontend#readme)).
- `backend/` — API REST em Laravel com PostgreSQL/PostGIS, Redis e filas via Horizon ([README do backend](https://github.com/nahel-argama/cultiva-backend#readme)).
- `product-source/` — serviço em Python (FastAPI e DuckDB) que importa e expõe os preços mensais da CONAB/Prohort ([README do product-source](https://github.com/nahel-argama/product-source#readme)).
- `documents/` — documentos de gestão do projeto (termo de abertura, EAP, cronograma, matriz de risco, entre outros) e diagramas UML.

## Como clonar

Clone o repositório já baixando os submódulos:

```bash
git clone --recurse-submodules https://github.com/nahel-argama/cultiva.git
```

Se já tiver clonado sem `--recurse-submodules`, inicialize os submódulos na raiz do repositório:

```bash
git submodule update --init --recursive
```

## Ordem para rodar localmente

Para subir o ambiente completo, siga esta ordem usando as instruções de cada repositório:

1. **Product Source** (`product-source/`, porta `8001`) — catálogo de produtos e preços de referência da CONAB. Veja o [README do product-source](https://github.com/nahel-argama/product-source#readme).
2. **Backend** (`backend/`, porta `80`) — API Laravel, PostgreSQL/PostGIS, Redis e worker. Veja o [README do backend](https://github.com/nahel-argama/cultiva-backend#readme).
3. **Frontend** (`frontend/`, porta `5173`) — aplicação web em Vue 3. Veja o [README do frontend](https://github.com/nahel-argama/cultiva-frontend#readme).
