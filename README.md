# Olá, eu sou o Derick

**Analista de Sistemas** com base em qualidade de software. Trabalho com ERP web, onde transformo pedidos de cliente em regras de negócio claras, investigo o impacto de cada mudança antes de ela chegar ao usuário e valido o que foi entregue.

```
pedido do cliente → regra de negócio → impacto no sistema → teste com evidência → entrega
```

**[Ver o portfólio completo →](https://derickivandel5-jpg.github.io)** projetos, regras de negócio que escrevi, método de validação e como eu penso.

### O que eu faço no dia a dia

- **Análise de requisitos e regras de negócio:** transformo o chamado em regras objetivas, dizendo em que situação cada uma vale e qual o resultado esperado.
- **Testes funcionais e regressivos:** planos de teste por tela, cenários positivos e negativos, evidência de cada passo.
- **Validação fiscal:** conferência de XML (NF-e, CT-e, MDF-e) contra o schema oficial e as Notas Técnicas.
- **SQL Server:** consultas para provar o que a tela mostra e medir o impacto de uma correção.
- **Revisão de mudanças:** leitura de diff e pull requests para saber o que testar e o que pode quebrar.
- **Automação com IA:** fluxos reutilizáveis para pré-análise, documentação e evidências de teste.

### Projeto em destaque: Rotina

Um sistema web de **conferência financeira** para pequenas empresas: compara o relatório do ERP com o extrato do banco, classifica as saídas por conta e centro de custo, faz rateio e fecha um **DRE de caixa** que bate com o extrato.

[![Rotina](imagens/rotina-capa.jpg)](https://derickivandel5-jpg.github.io/#rotina)

| | |
|---|---|
| ![Conferir recebimentos](imagens/rotina-1-conferir.jpg) | ![Rateio](imagens/rotina-2-rateio.jpg) |
| ![DRE de caixa](imagens/rotina-3-dre.jpg) | ![Prova com o extrato](imagens/rotina-4-prova.jpg) |

**Destaques técnicos**
- JavaScript puro e Node.js, sem framework.
- Supabase (PostgreSQL) com segurança por linha: cada conta só enxerga o que é dela.
- Login por convite, painel de administração e área "Minha conta".
- Valores sempre em centavos inteiros: nenhum arredondamento esconde diferença.
- 104 testes automáticos, com um banco simulado para provar login, conflitos e exclusão de conta.

[Ver o vídeo de apresentação (1min43)](https://derickivandel5-jpg.github.io/#rotina) · código em repositório privado.

### Ferramentas

`SQL Server` · `Git` · `Azure DevOps` · `JavaScript` · `Node.js` · `PostgreSQL / Supabase` · `HTML e CSS` · `XML e XSD fiscais`

**Aprendendo agora:** C# e Angular.

### Contato

[Portfólio](https://derickivandel5-jpg.github.io) · [LinkedIn](https://www.linkedin.com/in/derick-ivandel-scherer-2046042a6/) · derickscherer.dev@gmail.com
