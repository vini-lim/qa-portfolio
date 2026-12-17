# Relatório de Execução — ServeRest API

Nenhum bug foi encontrado nos cenários testados. Uma limitação da API foi documentada.

---

## LIM-001 | PATCH não é suportado (Erro 405)

**ID do Caso de Teste relacionado:** CT-007  
**Classificação:** Limitação conhecida, não é bug

### Pré-condições

- API ServeRest rodando em `http://localhost:3000`

### Base para o teste

Plano de Testes, seção 8 — `PATCH` em `/usuarios/{_id}` não é suportado.

### Passos para Reprodução

1. Enviar requisição `PATCH` para `http://localhost:3000/usuarios/{_id}`
2. Incluir body com dados parciais: `{"email": "novo@email.com"}`
3. Observar a resposta

### Resultado Esperado

`405 Method Not Allowed`, pois a API não oferece esse método.

### Resultado Obtido

`405 Method Not Allowed` — conforme o esperado.

### Alternativa

Usar `PUT`, que exige o envio de todos os campos obrigatórios.

---

## Resumo

| Item | Total |
|---|---|
| Bugs encontrados | 0 |
| Limitações documentadas | 1 |
