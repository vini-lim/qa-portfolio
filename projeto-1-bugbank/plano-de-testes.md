# Plano de Testes — BugBank

## 1. Objetivo
Validar as funcionalidades principais do BugBank, identificando defeitos 
de funcionalidade, usabilidade e validação de dados.

## 2. Escopo
### Dentro do escopo:
- Cadastro de conta
- Login / Logout
- Transferência entre contas
- Visualização de extrato

### Fora do escopo:
- Testes de performance
- Testes de segurança

## 3. Tipos de Teste
- Teste funcional (caixa-preta)
- Teste exploratório

## 4. Critérios de Entrada
- Ambiente acessível em bugbank.netlify.app
- Navegador atualizado (Chrome ou Firefox)

## 5. Critérios de Saída
- 100% dos casos de teste executados
- Todos os bugs documentados com evidência

## 6. Ambiente
- URL: https://bugbank.netlify.app
- Navegador: Chrome (versão mais recente)
- OS: Windows / MacOS / Linux

## 7. Ferramentas
- Navegador para execução
- GitHub para documentação
- Snipping Tool / Lightshot para evidências (prints)

## 8. Requisitos e premissas

Base: [requisitos publicados pelo BugBank](https://bugbank.netlify.app/requirements).

| Comportamento | Origem |
|---|---|
| Nome, e-mail, senha e confirmação obrigatórios | Requisito de Cadastro |
| Valor de transferência maior que zero | Requisito de Transferência |
| Transferir só com saldo igual ou maior que o valor | Requisito de Transferência |
| Extrato com data e tipo da transação | Requisito de Extrato |
| Senha com no mínimo 6 caracteres | Premissa (não há requisito) |
| E-mail em formato válido | Premissa (não há requisito) |

