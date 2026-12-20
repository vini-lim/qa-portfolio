# Relatório de Bugs — BugBank

Este documento reúne os bugs encontrados durante a execução dos testes manuais no BugBank.

---

## BUG-002 | Extrato não exibe o tipo da transação

**ID do Caso de Teste relacionado:** CT-010  
**Severidade:** Média  
**Prioridade:** Média  

**Pré-condições:**  
Ter ao menos uma transferência realizada entre duas contas.

**Base para o teste:**  
Assunção de Requisito — o extrato deve apresentar informações suficientes para identificação da transação, incluindo data, valor e tipo.

**Passos para reprodução:**
1. Realizar uma transferência entre duas contas.
2. Acessar a aba "Extrato" da conta de origem.
3. Verificar as informações exibidas para a transação registrada.
4. Repetir a verificação na conta de destino.

**Resultado Esperado:**  
O extrato deve exibir a data, o valor e o tipo da transação, permitindo identificar se a movimentação foi enviada ou recebida.

**Resultado Obtido:**  
O extrato exibiu a data e o valor da transação, porém não apresentou o tipo da movimentação.

**Evidência:**  
Print do extrato sem o tipo da transação:  
![BUG-002 - extrato sem tipo](./evidencias/bug-002-extrato-sem-tipo.png)

**Ambiente:**  
- Navegador: Google Chrome (aba anônima)
- Sistema: BugBank (https://bugbank.netlify.app)


---

## BUG-003 | Campo Nome em branco não exibe mensagem de campo obrigatório

**ID do Caso de Teste relacionado:** CT-004  
**Severidade:** Baixa  
**Prioridade:** Média  

**Pré-condições:**  
Estar na tela de cadastro do BugBank.

**Base para o teste:**  
Requisito de Cadastro: sem preencher o nome, o sistema deve exibir "Nome não pode ser vazio".

**Passos para reprodução:**
1. Deixar todos os campos do cadastro em branco.
2. Clicar em "Cadastrar".

**Resultado Esperado:**  
O campo Nome exibe "Nome não pode ser vazio".

**Resultado Obtido:**  
O campo Nome não exibe mensagem. E-mail, Senha e Confirmação de senha exibem "É campo obrigatório".

**Evidência:**  
Print campo Nome sem mensagem de obrigatório:  
<img width="1757" height="842" alt="bug-003-campo-nome-sem-mensagem" src="https://github.com/user-attachments/assets/24789ebb-e018-433b-90b5-48e2701d3e11" />


**Ambiente:**  
- Navegador: Google Chrome (aba anônima)
- Sistema: BugBank (https://bugbank.netlify.app)

---

# Sugestões de melhoria

## MEL-001 (antes BUG-001) | Exigir tamanho mínimo de senha no cadastro

**ID do Caso de Teste relacionado:** CT-003  
**Tipo:** Sugestão de melhoria  
**Prioridade sugerida:** Média  

**Pré-condições:**  
Estar na tela de cadastro do BugBank.

**Base:**  
Os requisitos de Cadastro não definem tamanho mínimo de senha. A sugestão vem do risco de senhas fracas.

**Passos para reprodução:**
1. Preencher o nome com "Teste Senha".
2. Preencher o e-mail com "teste03@qa.com".
3. Preencher a senha com "12".
4. Confirmar a senha com "12".
5. Clicar em "Cadastrar".

**Comportamento sugerido:**  
Impedir o cadastro e informar o tamanho mínimo aceito.

**Comportamento atual:**  
O sistema criou a conta normalmente, aceitando uma senha com apenas 2 dígitos.

**Evidências:**  
Tela de preenchimento do cadastro:  
![BUG-001 - preenchimento](./evidencias/bug-001-senha-2-digitos.png)

Tela de confirmação do cadastro realizado com sucesso:  
![BUG-001 - confirmação](./evidencias/bug-001-senha-2-digitos-confirmacao.png)

**Ambiente:**  
- Navegador: Google Chrome (aba anônima)
- Sistema: BugBank (https://bugbank.netlify.app)
