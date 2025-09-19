# azure-functions

Criar um gerenciador de catálogos da Netflix com Azure Functions e banco de dados é uma ótima forma de aplicar arquitetura serverless em um projeto real e escalável. 

---

# Estrutura do Projeto

1. **Backend Serverless com Azure Functions**
   - Use Azure Functions v3 com .NET Core 3 para criar endpoints que gerenciam os dados dos catálogos (filmes, séries, gêneros, etc.).

2. **Banco de Dados**
   - Você pode usar Azure Table Storage, Cosmos DB ou até SQL Database, dependendo da complexidade dos dados.

3. **Processamento de Arquivos**
   - Se quiser importar catálogos via arquivos (CSV, JSON), use gatilhos de Blob Storage.

---

# Interface e Gestão

- Para gerenciar os dados do catálogo e criar dashboards, você pode integrar com ferramentas externas ou desenvolver uma interface web.
