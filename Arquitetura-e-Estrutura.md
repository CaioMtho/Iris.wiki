# Detalhamento da Arquitetura e Estrutura de Dados

> As informações aqui levam em conta o esperado para o protótipo de Iris

## 2.1. Diagrama de Arquitetura

A arquitetura do protótipo do Íris é consolidada em um único servidor de aplicação, containerizado para facilitar o desenvolvimento e a implantação local. A stack tecnológica é composta por Python 3.11, PyTorch, FastAPI, Svelte e PostgreSQL.

```mermaid
graph TD
    subgraph "Ambiente Containerizado (Docker)"
        direction LR
        C[Backend - FastAPI em Python 3.11]

        subgraph C
            direction TB
            C1(API RESTful)
            C2(Servidor de Arquivos Estáticos)
            C3(Módulo de IA/NLP com PyTorch)
        end
    end

    A[Usuário] -->|Acessa via HTTP/HTTPS| C2
    B[Interface Web - Svelte] -.->|Compilado para| C2
    C2 -->|Interage com| C1
    C1 -->|Processa/Analisa| C3
    C1 -->|Persistência de Dados| D(Banco de Dados - PostgreSQL + pgvector)
    F[Fontes de Dados Abertos do Estado] -->|Coleta/Pré-processamento| C1
```

*   **Aplicação Containerizada (Docker):** O backend do protótipo é executado localmente usando containers Docker, garantindo consistência e facilidade de configuração.
*   **Backend (FastAPI em Python 3.11):** O servidor de aplicação tem as seguintes responsabilidades:
    *   **API RESTful:** Expõe os endpoints para as funcionalidades de análise, consulta e comparação.
    *   **Servidor de Arquivos Estáticos:** Serve a aplicação frontend (Svelte) compilada.
    *   **Módulo de IA/NLP com PyTorch:** O processamento de linguagem natural e os modelos de machine learning (PyTorch) rodam dentro do mesmo processo do servidor FastAPI.
*   **Interface Web (Svelte):** O frontend é desenvolvido com Svelte. O código Svelte é compilado em HTML, CSS e JavaScript estáticos, que são servidos diretamente pelo FastAPI.
*   **Banco de Dados (PostgreSQL com pgvector):** Uma instância do PostgreSQL é utilizada. Para o protótipo, ele roda localmente na máquina do desenvolvedor.

## 2.2. Estrutura de Pastas do Projeto

A estrutura de pastas do projeto Íris é organizada para promover a modularidade, clareza e facilitar a colaboração. A seguir, uma projeção da estrutura principal:

```
iris/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── services/
│   │   ├── Dockerfile
│   │   └── main.py
│   ├── ml/
│   │   ├── models/
│   │   ├── processing/
│   │   └── training/
│   ├── static/
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── routes/
│   │   └── App.svelte
│   ├── package.json
│   ├── Dockerfile
│   └── svelte.config.js
├── scripts/
├── CONTRIBUTING.md
├── docker-compose.yml
└── README.md
```

### Descrição das Pastas:

*   **`iris/`**: Diretório raiz do projeto.
*   **`backend/`**: Contém todo o código-fonte do servidor FastAPI e módulos Python relacionados.
    *   **`app/`**: Onde reside a lógica principal da aplicação FastAPI.
        *   **`api/`**: Define os endpoints da API RESTful.
        *   **`core/`**: Contém configurações, constantes e utilitários globais.
        *   **`db/`**: Lógica de conexão e interação com o banco de dados.
        *   **`models/`**: Definição dos modelos de dados (Pydantic para API, SQLAlchemy para ORM).
        *   **`services/`**: Lógica de negócio e serviços que orquestram as operações.
        *   **`main.py`**: Ponto de entrada da aplicação FastAPI.
    *   **`ml/`**: Módulos específicos para Machine Learning e Processamento de Linguagem Natural.
        *   **`models/`**: Modelos de IA treinados e pré-treinados (ex: BERTimbau).
        *   **`processing/`**: Funções para pré-processamento de texto e geração de embeddings.
        *   **`training/`**: Scripts e notebooks para treinamento e avaliação de modelos de IA.
    *   **`static/`**: Diretório onde os arquivos estáticos compilados do frontend (Svelte) são servidos pelo FastAPI.
    *   **`requirements.txt`**: Lista de dependências Python do backend.
*   **`frontend/`**: Contém o código-fonte da aplicação Svelte.
    *   **`public/`**: Arquivos estáticos públicos (ex: `index.html`, `favicon.ico`).
    *   **`src/`**: Código-fonte Svelte.
        *   **`components/`**: Componentes Svelte reutilizáveis.
        *   **`routes/`**: Páginas e rotas da aplicação Svelte.
        *   **`App.svelte`**: Componente raiz da aplicação Svelte.
    *   **`package.json`**: Gerenciador de pacotes Node.js para o frontend.
    *   **`svelte.config.js`**: Configurações do Svelte.
*   **`scripts/`**: Scripts auxiliares para tarefas como ingestão de dados, migrações de banco de dados, etc.
*   **`CONTRIBUTING.md`**: Guia de contribuição para o projeto
*   **`Dockerfile`**: Define a imagem Docker para o backend.
*   **`README.md`**: Informações gerais sobre o projeto.

## 2.3. Estrutura de Dados

O esquema do banco de dados foi projetado para robustez e capacidade de auditoria, mantendo a simplicidade para o protótipo.

### Tabelas

#### Tabela `politicos`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único do político.                                       | Chave Primária, `default: gen_random_uuid()`                        |
| `nome`                 | VARCHAR(255) | Nome completo do político.                                             |                                                                     |
| `partido`              | VARCHAR(50)  | Partido político.                                                      |                                                                     |
| `cargo`                | VARCHAR(100) | Cargo atual (ex: Deputado Federal, Senador).                           |                                                                     |
| `ideologia_eco`        | REAL         | Pontuação no Eixo Econômico (0-10).                                    |                                                                     |
| `ideologia_soc`        | REAL         | Pontuação no Eixo Sociocultural (0-10).                                |                                                                     |
| `ideologia_aut`        | REAL         | Pontuação no Eixo Autoritarismo (0-10).                                |                                                                     |
| `ideologia_amb`        | REAL         | Pontuação no Eixo Ambiental (0-10).                                    |                                                                     |
| `ideologia_est`        | REAL         | Pontuação no Eixo Estatal-Comunitário (0-10).                          |                                                                     |
| `embedding_ideologia`  | VECTOR(768)  | Vetor de embedding normalizado do perfil ideológico.                   | Índice HNSW/IVFFlat para buscas rápidas.                             |
| `ici`                  | REAL         | Último Índice de Coerência Ideológica calculado (0-100).               |                                                                     |
| `historico_ici`        | JSONB        | Array de objetos com histórico do ICI (ex: `[{"data": "2025-06-21", "ici": 85.5}]`). |                                                                     |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |

#### Tabela `documentos_politicos`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único do documento.                                      | Chave Primária, `default: gen_random_uuid()`                        |
| `politico_id`          | UUID         | ID do político associado (se aplicável).                               | Chave Estrangeira para `politicos.id`                               |
| `titulo`               | VARCHAR(500) | Título do documento.                                                   |                                                                     |
| `tipo`                 | VARCHAR(50)  | Tipo de documento (ex: 'discurso', 'projeto_lei', 'pec', 'plano_governo', 'noticia'). |                                                                     |
| `data_publicacao`      | DATE         | Data de publicação/ocorrência do documento.                            |                                                                     |
| `url_fonte`            | TEXT         | URL da fonte original do documento.                                    |                                                                     |
| `conteudo_original`    | TEXT         | Conteúdo textual completo do documento.                                |                                                                     |
| `resumo_simplificado`  | TEXT         | Resumo gerado para documentos legislativos.                            |                                                                     |
| `embedding_documento`  | VECTOR(768)  | Vetor de embedding normalizado do conteúdo do documento.               | Índice HNSW/IVFFlat para buscas rápidas.                             |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |

#### Tabela `promessas`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único da promessa.                                       | Chave Primária, `default: gen_random_uuid()`                        |
| `politico_id`          | UUID         | ID do político que fez a promessa.                                     | Chave Estrangeira para `politicos.id`                               |
| `descricao`            | TEXT         | Descrição da promessa.                                                 |                                                                     |
| `data_promessa`        | DATE         | Data em que a promessa foi feita.                                      |                                                                     |
| `viabilidade`          | VARCHAR(20)  | Classificação da viabilidade (ex: 'alta', 'media', 'baixa').           |                                                                     |
| `status`               | VARCHAR(50)  | Status da promessa (ex: 'em_andamento', 'cumprida', 'nao_cumprida', 'abandonada'). |                                                                     |
| `categoria_tematica`   | VARCHAR(100) | Categoria da promessa (ex: 'Saúde', 'Educação', 'Economia').         |                                                                     |
| `data_cumprimento`     | DATE         | Data em que a promessa foi cumprida.                                   | Nulo se não cumprida.                                               |
| `fontes_verificacao`   | TEXT         | URLs ou referências de notícias/documentos que comprovam o status.     |                                                                     |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |

#### Tabela `votacoes`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único da votação.                                        | Chave Primária, `default: gen_random_uuid()`                        |
| `documento_id`         | UUID         | ID do documento legislativo votado.                                    | Chave Estrangeira para `documentos_politicos.id`                    |
| `data_votacao`         | DATE         | Data da votação.                                                       |                                                                     |
| `resultado`            | VARCHAR(50)  | Resultado da votação (ex: 'aprovado', 'reprovado').                    |                                                                     |
| `descricao`            | TEXT         | Breve descrição da votação.                                            |                                                                     |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |

#### Tabela `votos_politicos`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único do voto.                                           | Chave Primária, `default: gen_random_uuid()`                        |
| `votacao_id`           | UUID         | ID da votação.                                                         | Chave Estrangeira para `votacoes.id`                                |
| `politico_id`          | UUID         | ID do político que votou.                                              | Chave Estrangeira para `politicos.id`                               |
| `voto`                 | VARCHAR(20)  | Voto do político (ex: 'sim', 'nao', 'abstencao', 'ausente').           |                                                                     |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |

#### Tabela `incoerencias`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único da incoerência.                                    | Chave Primária, `default: gen_random_uuid()`                        |
| `politico_id`          | UUID         | ID do político envolvido.                                              | Chave Estrangeira para `politicos.id`                               |
| `documento_referencia_id` | UUID         | ID do documento (discurso/votação) que gerou a incoerência.            | Chave Estrangeira para `documentos_politicos.id`                    |
| `tipo_incoerencia`     | VARCHAR(50)  | Tipo de incoerência (ex: 'discurso_votacao', 'discurso_promessa').     |                                                                     |
| `descricao`            | TEXT         | Descrição detalhada da incoerência.                                    |                                                                     |
| `gravidade`            | VARCHAR(20)  | Gravidade da incoerência (ex: 'baixa', 'media', 'alta').               |                                                                     |
| `data_deteccao`        | TIMESTAMPTZ  | Data em que a incoerência foi detectada.                               | `default: now()`                                                    |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |

#### Tabela `usuarios_perfis_ideologicos`

| Campo                  | Tipo         | Descrição                                                              | Notas                                                               |
| :--------------------- | :----------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `id`                   | UUID         | Identificador único do perfil.                                         | Chave Primária, `default: gen_random_uuid()`                        |
| `data_criacao`         | TIMESTAMPTZ  | Data de criação do perfil.                                             | `default: now()`                                                    |
| `ideologia_eco`        | REAL         | Pontuação no Eixo Econômico (0-10).                                    |                                                                     |
| `ideologia_soc`        | REAL         | Pontuação no Eixo Sociocultural (0-10).                                |                                                                     |
| `ideologia_aut`        | REAL         | Pontuação no Eixo Autoritarismo (0-10).                                |                                                                     |
| `ideologia_amb`        | REAL         | Pontuação no Eixo Ambiental (0-10).                                    |                                                                     |
| `ideologia_est`        | REAL         | Pontuação no Eixo Estatal-Comunitário (0-10).                          |                                                                     |
| `embedding_ideologia`  | VECTOR(768)  | Vetor de embedding normalizado do perfil ideológico do usuário.       | Índice HNSW/IVFFlat para buscas rápidas.                             |
| `created_at`           | TIMESTAMPTZ  | Data de criação do registro.                                           | `default: now()`                                                    |
| `updated_at`           | TIMESTAMPTZ  | Data da última atualização do registro.                                | `default: now()`                                                    |


