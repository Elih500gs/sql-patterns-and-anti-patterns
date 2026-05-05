# SQL Patterns and Anti-Patterns

Este projeto apresenta boas práticas em SQL voltadas para análise de dados em ambientes de negócio.

Mais do que mostrar consultas corretas, o foco é demonstrar como escrever SQL que responda perguntas de negócio com clareza, rapidez e segurança, evitando problemas de performance e falhas em pipelines.

---

##  Objetivo

Ajudar analistas de dados a estruturar consultas SQL que:

- respondam perguntas de negócio de forma objetiva
- sejam eficientes e performáticas
- sejam fáceis de manter e revisar
- não comprometam pipelines e dashboards

---

##  Contexto

Em ambientes corporativos, SQL não é apenas uma linguagem de consulta.

Ele é utilizado para:

- alimentar dashboards
- gerar relatórios
- apoiar decisões estratégicas
- sustentar pipelines de dados

Consultas mal estruturadas podem:

- aumentar o tempo de execução
- consumir recursos desnecessários
- gerar resultados inconsistentes
- dificultar manutenção
- quebrar pipelines de análise ou BI

---

##  Exemplo rápido (do problema ao insight)

**Problema de negócio:**  
Após uma campanha agressiva de desconto de um concorrente, houve aumento no churn.

A equipe precisa entender rapidamente o comportamento de compra dos clientes antes e depois da campanha.

**Pergunta:**  
Quanto os clientes compraram antes e depois de `2025-03-15`?

**Anti-pattern:**
```sql
SELECT *
FROM vendas
WHERE YEAR(data_venda) = 2025;
````
**Pattern:**
```sql
SELECT
    cliente_id,
    SUM(CASE 
        WHEN data_venda < '2025-03-15' THEN valor 
        ELSE 0 
    END) AS compras_antes,
    
    SUM(CASE 
        WHEN data_venda >= '2025-03-15' THEN valor 
        ELSE 0 
    END) AS compras_depois
FROM vendas
GROUP BY cliente_id;
````
**Impacto:**

- consulta direcionada ao problema de negócio  
- melhor performance  
- evita leitura desnecessária  
- reduz risco de impacto em pipelines  
