# 🧩 Idempotency InMemory Validator – MuleSoft

Este projeto demonstra como implementar **validação de idempotência** em integrações MuleSoft utilizando diferentes estratégias de armazenamento:

- ✅ **InMemory (Object Store)**
- ⏳ **Redis (Em breve)**
- 🗄️ **PostgreSQL (Em breve)**

O objetivo é garantir que mensagens duplicadas não sejam processadas mais de uma vez, assegurando **consistência transacional** em sistemas distribuídos.

---

## 🚀 Módulo Atual – InMemory Validator

O fluxo principal utiliza o **Object Store** interno do MuleSoft para armazenar as chaves de idempotência por um período de 1 hora.

### 🔁 Fluxo `idempotency-validator-main`

| Etapa | Componente | Descrição |
|-------|-------------|-----------|
| 1 | `HTTP Listener` | Recebe requisições `POST /api/orders` |
| 2 | `Logger` | Loga o payload recebido |
| 3 | `Idempotent Message Validator` | Valida se a chave `idempotenceKey` já foi processada |
| 4 | `Transform Message` | Retorna resposta de sucesso |
| 5 | `Error Handler` | Trata mensagens duplicadas (erro `DUPLICATE_MESSAGE`) |


Exemplo:
```bash
curl -X POST http://localhost:8081/api/orders   -H "Content-Type: application/json"   -d '{
        "idempotenceKey": "order-12345",
        "orderId": "ABC123",
        "amount": 500
      }'
```

---

## 🧠 Checklist das Implementações

| Integração | Status | Descrição |
|-------------|:-------:|-----------|
| 🧩 **InMemory (Object Store)** | ✅ Concluído | Uso do `object-store` com TTL e limite de entradas |
| 🗄️ **PostgreSQL** | ⏳ Em desenvolvimento | Armazenamento de chaves em tabela dedicada |
| 🔗 **Redis** | ⏳ Em desenvolvimento | Armazenamento distribuído de chaves para ambientes escaláveis |

---

## ⚙️ Execução do Projeto

1. Importe o projeto no **Anypoint Studio**.
2. Verifique as dependências do `mule-artifact.json`.
3. Execute o aplicativo localmente (`Run as Mule Application`).
4. Faça chamadas HTTP conforme o exemplo acima.

---

## 🧾 Respostas Esperadas

### ✅ Sucesso
```json
{
  "status": "Success",
  "message": "Order received successfully"
}
```

### ⚠️ Duplicado
```json
{
  "status": "Error",
  "message": "Duplicate order received",
  "orderId": "ABC123"
}
```

---

## 🧩 Próximos Passos

- [ ] Criar módulo Redis com conector `mule-redis-connector`.
- [ ] Criar módulo PostgreSQL com conector `Database Connector`.
- [ ] Configurar políticas de retry e backoff.
- [ ] Publicar APIs no Exchange com documentação RAML.
- [ ] Adicionar testes MUnit.

---

## 🧑‍💻 Autor

**Giovane Roggen**  
Projetos MuleSoft e Integrações Java/Kotlin  
📧 [giovane.roggen@example.com]  
🌐 [linkedin.com/in/giovaneroggen](https://linkedin.com/in/giovaneroggen)

