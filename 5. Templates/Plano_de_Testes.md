# 📋 Template - Plano de Testes

> **Versão:** 1.0  
> **Última atualização:** 21/07/2026  
> **Autor:** Gustavo Barbosa  
> **Objetivo:** Servir como modelo padrão para elaboração de Planos de Teste dos projetos deste portfólio.

---

# 1. Objetivo

O Plano de Testes é um documento que define a estratégia utilizada para validar um sistema, funcionalidade ou aplicação.

Ele descreve o que será testado, como será testado, quais ferramentas serão utilizadas, quais riscos existem, quais são os critérios de início e término dos testes e quais artefatos serão produzidos durante o processo.

Este documento serve como referência durante todo o ciclo de testes.

---

# 2. Quando utilizar

O Plano de Testes deve ser elaborado antes da criação dos Casos de Teste e da execução dos testes.

Fluxo recomendado:

Requisitos
→ Plano de Testes
→ Casos de Teste
→ Execução
→ Registro de Bugs
→ Retestes
→ Relatório Final

---

# 3. Quem normalmente elabora

Em equipes de QA, este documento costuma ser elaborado por:

- QA Analyst
- QA Lead
- Test Analyst
- Test Manager (projetos maiores)

Em projetos menores, normalmente o próprio QA responsável pelo projeto cria e mantém este documento.

---

# 4. Boas práticas

✔ Definir claramente o objetivo do projeto.

✔ Informar exatamente o que será testado.

✔ Informar o que NÃO será testado.

✔ Utilizar linguagem objetiva.

✔ Atualizar o documento sempre que houver mudanças importantes.

✔ Manter o documento simples e de fácil leitura.

---

# 5. Erros comuns

❌ Criar um Plano de Testes genérico.

❌ Não definir o escopo.

❌ Não informar os riscos.

❌ Não documentar os ambientes utilizados.

❌ Criar um documento excessivamente complexo.

---

# =======================================================================
# TEMPLATE
# =======================================================================

# Plano de Testes

## 1. Informações Gerais

|     Campo     | Informação |
|---------------|------------|
| Projeto       |            |
| Sistema       |            |
| Versão        |            |
| Tipo de Teste |            |
| Ambiente      |            |
| Responsável   |            |
| Data          |            |

---

## 2. Objetivo

Descreva o objetivo principal deste ciclo de testes.

Exemplo:

Validar as funcionalidades de autenticação do sistema OrangeHRM antes da liberação para produção.

---

## 3. Escopo

### Em Escopo

Liste tudo que será testado.

Exemplo:

- Login
- Logout
- Recuperação de senha
- Cadastro de usuários

### Fora de Escopo

Liste o que NÃO será testado.

Exemplo:

- Performance
- Testes Mobile
- Testes de Segurança

---

## 4. Estratégia de Testes

Descreva como os testes serão realizados.

Exemplo:

- Testes Manuais
- Testes Funcionais
- Testes Exploratórios
- Testes de Regressão

---

## 5. Ambiente de Testes

|        Item         | Informação |
|---------------------|------------|
| Sistema Operacional |            |
| Navegador           |            |
| Banco de Dados      |            |
| Ferramentas         |            |
| URL                 |            |

---

## 6. Funcionalidades

Liste todas as funcionalidades previstas para este ciclo.

|   ID   | Funcionalidade | Status |
|--------|----------------|--------|
| F001   |                |        |
| F002   |                |        |
| F003   |                |        |

---

## 7. Critérios de Entrada

Condições necessárias para iniciar os testes.

Exemplo:

- Ambiente disponível.
- Sistema implantado.
- Usuário de testes criado.
- Banco atualizado.

---

## 8. Critérios de Saída

Condições para finalizar os testes.

Exemplo:

- Todos os Casos de Teste executados.
- Bugs críticos corrigidos.
- Evidências anexadas.
- Relatório Final concluído.

---

## 9. Riscos

|  Risco  |  Impacto  | Mitigação |
|---------|-----------|-----------|
|         |           |           |
|         |           |           |
|         |           |           |

---

## 10. Entregáveis

Durante este projeto serão produzidos os seguintes artefatos:

- Plano de Testes
- Casos de Teste
- Registro de Bugs
- Evidências
- Relatório Final
- Scripts de Automação (quando aplicável)

---

## 11. Cronograma

|      Etapa      | Status |
|-----------------|--------|
| Planejamento    |        |
| Casos de Teste  |        |
| Execução        |        |
| Retestes        |        |
| Relatório Final |        |

---

## 12. Histórico de Alterações

| Data | Alteração | Responsável |
|------|-----------|-------------|
|      |           |             |
|      |           |             |

---

# 6. Referências

- ISTQB Foundation Level
- IEEE 829 (Test Documentation)
- ISO/IEC/IEEE 29119
- TestRail Best Practices
- Atlassian QA Documentation