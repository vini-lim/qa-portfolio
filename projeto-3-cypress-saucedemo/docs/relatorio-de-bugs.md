# Relatório de Bugs e Ajustes — SauceDemo E2E

Este documento registra os comportamentos inesperados encontrados durante
a automação dos testes e os ajustes realizados para refletir o comportamento
real da aplicação.

---

## BUG-001 | Carrinho vazio não exibe mensagem de erro ao tentar fazer checkout

**ID do Cenário relacionado:** CT-008
**Severidade:** 🟡 Média
**Prioridade:** 🔵 Baixa
**Data de Descoberta:** 22/03/2026

### Descrição
Ao tentar fazer checkout com o carrinho vazio, era esperado que a aplicação
exibisse uma mensagem de erro informando que o carrinho está vazio.
O comportamento real é que a aplicação permite prosseguir normalmente
para a tela de checkout sem nenhuma validação.

### Passos para Reproduzir
1. Fazer login com `standard_user` / `secret_sauce`
2. Acessar o carrinho sem adicionar nenhum produto
3. Clicar em "Checkout"
4. Observar o comportamento

### Resultado Esperado
Mensagem de erro: `"Cart is empty"` ou similar impedindo o prosseguimento.

### Resultado Obtido
A aplicação redireciona normalmente para a tela de checkout
mesmo com o carrinho vazio, sem exibir nenhuma mensagem de erro.

### Impacto
Usuário consegue iniciar um processo de compra sem nenhum produto
selecionado, o que pode gerar pedidos vazios no sistema.

### Ajuste Realizado no Teste
O cenário foi adaptado para validar o comportamento real da aplicação:
verificar que o carrinho está vazio e que o botão de checkout está visível,
documentando a ausência de validação como limitação conhecida.

### Workaround
Nenhum workaround disponível para o usuário final.

---

## Observações técnicas da automação

Os itens abaixo não são defeitos do SauceDemo. São comportamentos que exigiram
ajuste no código dos testes.

### OBS-001 | `cy.type()` não aceita string vazia

**Cenário relacionado:** CT-011

O Cypress gera erro quando `cy.type()` recebe uma string vazia. Isso impedia
testar o checkout com o CEP em branco.

**Ajuste:** o método `preencherDados()`, em `CheckoutPage.js`, só digita no campo
quando existe valor. Com o CEP vazio, o campo fica intocado e o teste valida a
mensagem "Postal Code is required".

### OBS-002 | `/inventory.html` responde 404 no acesso direto

**Cenário relacionado:** CT-013

Ao acessar a rota diretamente após o logout, o servidor responde com status 404.
Por padrão, `cy.visit()` falha nesse caso, mesmo que a aplicação redirecione para
o login.

**Ajuste:** uso de `failOnStatusCode: false` no `cy.visit()`. O teste valida o que
importa para o usuário: o retorno à tela de login.

---

## Resumo

| Item | Total |
|---|---|
| Bugs da aplicação | 1 |
| Observações técnicas | 2 |
