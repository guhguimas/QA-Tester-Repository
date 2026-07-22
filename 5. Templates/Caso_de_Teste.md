# 🧪 Template - Caso de Teste

> **Versão:** 1.0
> **Última atualização:** 21/07/2026
> **Autor:** Gustavo Barbosa
> **Objetivo:** Servir como modelo padrão para criação de Casos de Teste deste portfólio.

---

# 1. Objetivo

O Caso de Teste descreve passo a passo como validar uma funcionalidade do sistema.

Seu objetivo é garantir que qualquer pessoa consiga executar exatamente o mesmo teste e obter o mesmo resultado esperado.

---

# 2. Quando utilizar

Após a elaboração do Plano de Testes.

Fluxo recomendado:

Plano de Testes

↓

Casos de Teste

↓

Execução

↓

Bug Report (caso necessário)

---

# 3. Quem normalmente cria

- QA Analyst
- QA Engineer
- Test Analyst

---

# 4. Boas práticas

✔ Um Caso de Teste deve validar apenas um cenário.

✔ Os passos devem ser claros.

✔ O resultado esperado deve ser objetivo.

✔ Evite textos longos.

✔ Sempre informar pré-condições.

✔ Sempre informar massa de teste quando necessária.

---

# 5. Erros comuns

❌ Misturar vários testes no mesmo Caso de Teste.

❌ Esquecer pré-condições.

❌ Resultado esperado subjetivo.

❌ Passos incompletos.

---

# ======================================================================
# TEMPLATE
# ======================================================================

# Caso de Teste

## Informações Gerais

|          Campo          | Informação |
|-------------------------|------------|
| ID                      |            |
| Projeto                 |            |
| Módulo                  |            |
| Funcionalidade          |            |
| Prioridade              |            |
| Severidade (caso falhe) |            |
| Autor                   |            |
| Data                    |            |

---

## Objetivo

Descreva rapidamente o objetivo deste Caso de Teste.

---

## Pré-condições

Liste tudo que deve existir antes da execução.

Exemplo:

- Usuário cadastrado.
- Sistema disponível.
- Banco atualizado.

---

## Massa de Teste

Informar os dados utilizados durante o teste.

Exemplo:

Usuário:

admin

Senha:

Admin123

---

## Passos para Execução

| Passo |  Ação  |
|-------|--------|
| 1     |        |
| 2     |        |
| 3     |        |
| 4     |        |

---

## Resultado Esperado

Descreva exatamente o comportamento esperado.

---

## Resultado Obtido

Preencher somente durante a execução.

---

## Evidências

Prints

Vídeos

Logs

Arquivos

---

## Status

⬜ Não Executado

🟨 Bloqueado

🟦 Em Execução

🟩 Aprovado

🟥 Reprovado

---

## Observações

Campo livre.

---

# Referências

- ISTQB Foundation
- IEEE 829
- ISO 29119