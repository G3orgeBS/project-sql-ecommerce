# Modelo lógico de banco de dados SQL para e-commerce

![Status](https://img.shields.io/badge/status-concluído-green)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)

Modelagem lógica completa de um banco de dados MySQL para um sistema de e-commerce: criação das tabelas, dados de teste e consultas analíticas respondendo perguntas de negócio. O modelo trata clientes pessoa física e jurídica de forma separada, múltiplas formas de pagamento por pedido e rastreamento de entregas.

## Estrutura do modelo

São **15 tabelas**, organizadas assim:

**Clientes e endereços**
- `clients` — cadastro base, com tipo PF/PJ
- `clientPF` / `clientPJ` — dados específicos de cada tipo (CPF, CNPJ, razão social)
- `addresses` — endereços do cliente (residencial, comercial, entrega)

**Catálogo e parceiros**
- `products` — produtos, categoria, preço e avaliação
- `suppliers` — fornecedores
- `sellers` — vendedores (PF ou PJ)
- `productStorage` — estoque

**Operação**
- `orders` — pedidos e status
- `payments` — pagamentos (um pedido pode ter várias formas de pagamento)
- `deliveries` — entregas e rastreamento

**Relacionamentos (N:N)**
- `productSupplier`, `productSeller`, `productOrder`, `storageLocation`

## Perguntas que as consultas respondem

O final do script traz consultas analíticas prontas, entre elas:

- Qual o perfil de gastos dos clientes (com desconto hipotético)?
- Quais empresas (PJ) fizeram pedidos acima de R$ 2.000?
- Qual a situação completa dos pedidos, com produtos, clientes e entregas?
- Qual a margem de lucro por fornecedor e produto?
- Existe sobreposição entre vendedores e fornecedores?
- Quais categorias têm melhor performance de vendas?
- Como o status de pagamento se relaciona com o status e o prazo de entrega?
- Quais clientes usam múltiplas formas de pagamento?

## Como reproduzir

1. Tenha um MySQL 8 rodando (local ou em contêiner).
2. Execute o script inteiro — ele cria o banco `ecommerce`, as tabelas, insere os dados de teste e roda as consultas:

```bash
mysql -u seu_usuario -p < project-ecommerce.sql
```

3. Para explorar, conecte no banco `ecommerce` e rode as consultas do final do arquivo uma a uma.

> Os dados inseridos são fictícios, apenas para demonstrar o modelo e as consultas.

## Tecnologias

- MySQL (DDL, DML, joins, agregações, subconsultas e `UNION`)

## Autor

George Barros — economista e analista de dados.
📧 g3orgebs@gmail.com
