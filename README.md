# Banco Vetorizado para IA

Criei esse ambiente em Docker para rodar um banco PostgreSQL já configurado com a extensão **pgvector**. A ideia é ter um setup pronto (só subir e usar) para projetos de IA que precisam de busca semântica ou arquiteturas de **RAG (Retrieval-Augmented Generation)** para armazenar e consultar embeddings.

## O que foi usado

* Docker & Docker Compose
* PostgreSQL 16
* pgvector

## Estrutura de arquivos

```text
.
├── docker-compose.yml
├── init.sql
└── README.md

```

## Configurações padrão (Local)

| Parâmetro | Valor |
| --- | --- |
| Host | localhost |
| Porta | 5432 |
| Usuário | admin |
| Senha | senha123 |
| Banco de dados | vector_db |
| Container | ia-vector-db |

> ⚠️ Essas credenciais são apenas para rodar local e estudar. Se for levar para produção, não esqueça de mudar a senha e proteger os acessos usando variáveis de ambiente (`.env`).

## Como subir o banco

Para iniciar a estrutura, é só rodar o comando abaixo na raiz do projeto:

```bash
docker-compose up -d

```

Esse comando baixa a imagem correta, cria o container e já deixa o PostgreSQL pronto com a extensão ativada.

## Testando o setup

Para confirmar se o container subiu sem problemas:

```bash
docker ps

```

*(O container `ia-vector-db` deve aparecer na lista de ativos).*

Para checar se a extensão `pgvector` realmente foi instalada com sucesso:

```bash
docker exec ia-vector-db psql -U admin -d vector_db -c "\dx"

```

A extensão `vector` precisa constar na listagem que vai aparecer no terminal.

## Como acessar o banco via terminal

Se quiser rodar queries direto no banco:

```bash
docker exec -it ia-vector-db psql -U admin -d vector_db

```

Já dentro do terminal do Postgres, você pode listar as tabelas criadas com:

```sql
\dt

```

## Banco inicializado (init.sql)

O projeto usa o arquivo `init.sql` para automatizar o primeiro boot. Ele cria a extensão e uma tabela de exemplo chamada `documents`:

```sql
CREATE TABLE IF NOT EXISTS documents (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    embedding vector(1536),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

A coluna `embedding vector(1536)` está configurada com 1536 dimensões, que é o padrão bem comum usado pelos modelos de embeddings da OpenAI.

## Como resetar ou parar tudo

Para parar o container e limpar os dados (inclusive o volume persistente do banco) para recomeçar do zero:

```bash
docker-compose down -v

```

*(O `-v` é essencial aqui se você quiser deletar o volume e forçar o banco a ler o `init.sql` novamente na próxima subida).*

## Troubleshooting

| Problema | O que pode ser | Como resolver |
| --- | --- | --- |
| Porta 5432 já ocupada | Você já tem outro PostgreSQL rodando nativo na máquina | No `docker-compose.yml`, mude a porta externa de `5432:5432` para `5433:5432` |
| Extensão `vector` não encontrada | Subiu com uma imagem padrão do Postgres | Garanta que o compose está apontando para `pgvector/pgvector:pg16` |
| O `init.sql` não executou | O volume já existia de uma execução anterior | Rode `docker-compose down -v` para limpar os volumes antigos e suba de novo |
| Banco recusando conexão de primeira | O Postgres ainda está terminando o processo de inicialização | Aguarde alguns segundos para o banco subir totalmente e tente novamente |

## Notas de arquitetura

Montei esse setup seguindo boas práticas de desenvolvimento moderno:

* **Ambiente isolado (Cloud Native):** Usar Docker garante que o banco vai rodar exatamente igual na minha máquina, na sua ou no ambiente de deploy, sem o clássico problema de "na minha máquina funciona".
* **Alinhado com 12-Factor App:** Configurações fáceis de externalizar, serviços de apoio (banco de dados) totalmente desacoplados e infraestrutura reproduzível por código.
* **Foco em IA:** O banco deixa de ser apenas um repositório relacional e passa a funcionar como um motor de busca semântica por proximidade vetorial, eliminando a dependência de buscas textuais burras (estilo `LIKE %texto%`).