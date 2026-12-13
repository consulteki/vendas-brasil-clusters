# Vendas no Brasil: clusters e análise exploratória

Painel em um único arquivo HTML, com mapa por estado, clusters de vendas e análise exploratória.

## Como usar

Abra o `index.html` no navegador. Ele funciona sem internet.

## Dados

- Vendas: recorte do Brasil da base de exemplo **Superstore** (Exemplo - Superloja), distribuída com o Tableau. São dados fictícios de demonstração e não representam uma empresa real. A página não inclui nomes nem códigos de clientes.
- Contorno dos estados: malhas territoriais do IBGE.
- A base tem pedidos com data até 30/12/2026.

## Método

Clusters de estados por k-means (4 grupos) sobre vendas, clientes, margem e ticket médio do período todo. A separação é fraca (silhouette 0,37): use para explorar, não como segmentação definitiva.