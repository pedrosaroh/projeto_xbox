# Criando um Dashboard de Vendas do Xbox com Excel

## Desafio

O objetivo foi criar um dashboard de vendas, com foco na organização e visualização de dados. Transformar dados brutos em informações visuais claras e úteis, permitindo uma análise eficaz do desempenho de vendas e a tomada de decisões baseadas em dados.

### Contexto ❕

A base de dados possui dados de vendas durante todo o ano de 2024, com as seguintes informações:
- Subscriber ID: Identificação única de cada cliente;
- Name: Nome completo do cliente;
- Plan: Tipo de plano escolhido pelo cliente, podendo ser uma das categorias: Standard, Core e Ultimate;
- Start Date: Data de início da assinatura do Xbox Game Pass;
- Auto Renewal: Renovação automática ativa ou não;
- Subscription Price: Preço da assinatura de acordo com a categoria (Standard=R$5, Core=R$10, Ultimate=R$15 );
- Subscription Type: Tempo da assinatura, podendo ser: Mensal, Quadrimestral ou Anual;
- EA Play Season Pass: Se o cliente possui ou não passe de temporada da EA Play;
- EA Play Season Pass Price: Caso o cliente possua o passe, qual o valor cobrado por esta;
- Minecraft Season Pass: Se o cliente possui ou não passe de temporada do jogo Minecraft;
- Minecraft Season Pass Price: Caso o cliente possua passe do item anterior, qual o valor cobrado;
- Coupon Value: Se o cliente usou um cupom de desconto, qual o valor deste cumpom;
- Total Value: Valor total cobrado do cliente, ou seja, a soma dos valores das assinaturas Xbox Game Pass, EA Play Season Pass e Minecraft Season Pass descontada o valor do cupom de desconto, caso o cliente tenha usado um.

### Perguntas de Negócios ❓

O projeto buscou responder as seguintes perguntas:
- **Pergunta 1 - Qual foi o faturamento Total de vendas de planos anuais (contendo todas as assinaturas agregadas)?** Através de gráfico, foi mostrado o total de vendas apenas de planos anuais, incluindo assinaturas de passes de temporada.
- **Pergunta 2 - Qual o faturamento Total de vendas de planos auais, separado por auto renovação ativa ou não ativa?** Também foi mostrado o total de vendas apenas de planos anuais, divididos por total de vendas com renovação automática ou não renovação automática.
- **Pergunta 3 -  Qual foi o faturamento Total de vendas de assinaturas do EA Play?** Através de card, foi mostrado o faturamento apenas das assinaturas do EA Play.
- **Pergunta 4 -  Qual foi o faturamento Total de vendas de assinaturas do Minecraft Season Pass?** Também, através de card, foi mostrado o faturamento total apenas das assinaturas do Minecraft Season Pass.


### Considerações 📌

- Além das perguntas anteriormente apresentadas, o dashboard também traz para o usuário um filtro que permite acompanhar os faturamentos para assinaturas Mensais e Quadrimestrais, além das Anuais;
- Para que a visualização fique melhor, recomenda-se ocultar Guias e Faixas de Opções, linhas de grade, títulos, barras de fórmulas;
- As planilhas de apoio encontram-se ocultas, pois não serão interessantes aos usuários.


## Aprendizados 📝

Esse projeto traz uma proposta interessante sobre o uso de tabelas dinâmicas como apoio à construção do Dashboard, porém sem aparecer diretamente na visualização. 
Também foi adicionado o uso de filtros interligando todas as visualizações, além da construção de elementos visuais, como gráficos e cards (a partir de agrupamento de formas e ícones), mostrando a flexibilidade de trabalho do Excel, de forma bem similar a outras ferramentas de visualização, como o Microsoft Power BI.