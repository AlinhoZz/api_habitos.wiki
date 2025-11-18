# 📚 Fitness API – Documentação

API REST para registro e acompanhamento de atividades físicas, metas de hábito e métricas de treino (corrida, ciclismo e musculação).
O foco é permitir que **cada usuário** gerencie seus próprios dados de treino com segurança usando **JWT**.

---

## 🔧 Stack & Tecnologias

* **Backend:** Django 5 + Django REST Framework
* **Banco de dados:** PostgreSQL
* **Autenticação:** JWT (access token + refresh token)
* **Infra:** Docker + Docker Compose
* **Seed de dados:** carga inicial de exercícios de musculação via scripts SQL em `db/init/`

---

## 🧱 Arquitetura Geral

Principais componentes:

* **App Django** (backend):

  * Models:

    * `Usuario`
    * `Exercicio`
    * `SessaoAtividade`
    * `MetricasCorrida`
    * `MetricasCiclismo`
    * `SerieMusculacao`
    * `MetaHabito`
    * `MarcacaoHabito`
  * ViewSets / Views:

    * `ExercicioViewSet`
    * `SessaoAtividadeViewSet`
    * `MetricasCorridaViewSet`
    * `MetricasCiclismoViewSet`
    * `SerieMusculacaoViewSet`
    * `MetaHabitoViewSet`
    * `MarcacaoHabitoViewSet`
    * `RegisterView`, `LoginView`, `RefreshTokenView`
    * `MeView` (dados do usuário logado)
    * `ChangePasswordView`
    * `healthz` (health check)
* **Banco PostgreSQL**:

  * Inicializado com script SQL em `./db/init`, incluindo:

    * criação das tabelas
    * seed inicial de exercícios (`INSERT INTO exercicios ...`)

---

## 🚀 Como Rodar o Projeto (Docker)

### 1. Pré-requisitos

* Docker
* Docker Compose

### 2. Arquivo `.env`

Na raiz do projeto (onde está o `docker-compose.yml`), criar um `.env` com algo nesse estilo:

```env
# Banco
POSTGRES_DB=fitness_db
POSTGRES_USER=fitness_user
POSTGRES_PASSWORD=fitness_password

# Django / API
DJANGO_SECRET_KEY=uma_chave_bem_grande_e_secreta
DJANGO_DEBUG=True

DB_NAME=${POSTGRES_DB}
DB_USER=${POSTGRES_USER}
DB_PASSWORD=${POSTGRES_PASSWORD}
DB_HOST=db
DB_PORT=5432

# JWT
JWT_SECRET_KEY=uma_chave_jwt_bem_secreta
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_LIFETIME_MINUTES=60
```

> Ajustar nomes conforme seu `settings.py`, se estiver diferente.

### 3. Subir containers

```bash
# Derruba qualquer coisa antiga
docker compose down -v

# Sobe o banco (aplica scripts de db/init automaticamente)
docker compose up -d db

# Depois sobe o backend
docker compose up -d web
```

Por padrão:

* Backend disponível em: `http://localhost:8000/`
* API em: `http://localhost:8000/api/`
* Endpoints de autenticação em: `http://localhost:8000/auth/...`

### 4. Seed de exercícios

O arquivo SQL em `./db/init` (por exemplo `schema.sql`) é montado no container em:

```yaml
volumes:
  - ./db/init:/docker-entrypoint-initdb.d:ro
```

O Postgres executa automaticamente esses arquivos **na primeira criação do volume**.
Se você alterou o script e quer recriar tudo do zero:

```bash
docker compose down -v
docker compose up -d db
```

Depois disso, a tabela `exercicios` já estará populada com os exercícios de musculação, e o endpoint `/api/exercicios/` retornará essa lista.

---

## 🔐 Autenticação & Tokens

A API usa **JWT** com dois tipos de token:

* **Access Token**

  * Usado no header: `Authorization: Bearer <access_token>`
  * Duração configurável em `settings.JWT_ACCESS_TOKEN_LIFETIME_MINUTES` (ex.: 60 minutos)
* **Refresh Token**

  * Retornado junto com o access token em `/auth/login/` e `/auth/register/`
  * Duração fixa de **7 dias** (`REFRESH_TOKEN_LIFETIME_DAYS = 7`)
  * Usado para obter um **novo access token** em `/auth/refresh/`

### Fluxo básico no front-end

1. Usuário se registra ou faz login → recebe `access_token` + `refresh_token`.
2. Front guarda:

   * `access_token` (ex.: em memória / storage seguro)
   * `refresh_token` (ex.: storage mais persistente, mas com cuidado)
3. Em cada requisição autenticada:

   * Enviar: `Authorization: Bearer <access_token>`
4. Se a API responder **401 Token expirado**:

   * Chamar `POST /auth/refresh/` com `refresh_token`
   * Atualizar o `access_token`
   * Repetir a requisição original

---

## 📡 Endpoints de Autenticação

### `POST /auth/register/`

Cria um novo usuário e já devolve tokens.

**Body exemplo:**

```json
{
  "nome": "Alisson",
  "email": "alisson@example.com",
  "senha": "minhasenha123"
}
```

**Resposta (201):**

```json
{
  "user": {
    "id": 1,
    "nome": "Alisson",
    "email": "alisson@example.com",
    "criado_em": "2025-11-17T23:10:16.486971-03:00"
  },
  "access_token": "<ACCESS_TOKEN>",
  "refresh_token": "<REFRESH_TOKEN>"
}
```

---

### `POST /auth/login/`

Realiza login e devolve tokens.

**Body:**

```json
{
  "email": "alisson@example.com",
  "senha": "minhasenha123"
}
```

**Resposta (200):** igual à do register.

---

### `POST /auth/refresh/`

Gera um **novo `access_token`** a partir de um `refresh_token` válido.

**Body:**

```json
{
  "refresh_token": "<REFRESH_TOKEN>"
}
```

**Resposta (200):**

```json
{
  "access_token": "<NOVO_ACCESS_TOKEN>"
}
```

Erros possíveis:

* `400` – `"Refresh token expirado."`
* `400` – `"Refresh token inválido: ..."`
* `400` – `"Tipo de token inválido para refresh."`
* `400` – `"Usuário não encontrado para este refresh token."`

---

### `GET /auth/me/`  *(requer Bearer)*

Retorna os dados do usuário autenticado.

**Header:**

```http
Authorization: Bearer <ACCESS_TOKEN>
```

---

### `PATCH /auth/me/`  *(requer Bearer)*

Atualiza dados do usuário logado (ex.: nome, talvez email, dependendo do serializer).

**Body exemplo:**

```json
{
  "nome": "Novo Nome"
}
```

---

### `DELETE /auth/me/`  *(requer Bearer)*

Apaga a conta do usuário autenticado.

Retorna `204 No Content`.

---

### `PATCH /auth/change-password/`  *(requer Bearer)*

Troca de senha do usuário autenticado.

**Body:**

```json
{
  "senha_atual": "minhasenha123",
  "nova_senha": "novaSenha456",
  "nova_senha_confirmacao": "novaSenha456"
}
```

Valida:

* senha atual correta
* confirmação igual à nova senha

---

## 🏋️ Catálogo de Exercícios

### `GET /api/exercicios/`  *(requer Bearer)*

Lista exercícios cadastrados (com seed inicial).

**Query params opcionais:**

* `search=` → busca por nome, grupo muscular ou equipamento.

Exemplo:

```http
GET /api/exercicios/?search=Peito
Authorization: Bearer <ACCESS_TOKEN>
```

**Resposta (200):**

```json
[
  {
    "id": 1,
    "nome": "Supino reto com barra",
    "grupo_muscular": "Peito",
    "equipamento": "Barra e banco"
  },
  ...
]
```

> **Uso típico:** front usa essa lista para montar selects/autocomplete na criação de séries de musculação.

---

## 🧍 Sessões de Atividade

### Modelo: `SessaoAtividade`

Campos principais:

* `usuario` (automático, vem do token)
* `modalidade`: `"corrida" | "ciclismo" | "musculacao"`
* `inicio_em`: datetime
* `duracao_seg`: inteiro ≥ 0 (opcional)
* `calorias`: inteiro ≥ 0 (opcional)
* `observacoes`: texto (opcional)

### `GET /api/sessoes-atividade/`  *(requer Bearer)*

Lista **somente** as sessões do usuário autenticado.

**Filtros suportados:**

* `modalidade=corrida|ciclismo|musculacao`
* `inicio_em_inicio=AAAA-MM-DD`
* `inicio_em_fim=AAAA-MM-DD`

Exemplo:

```http
GET /api/sessoes-atividade/?modalidade=corrida&inicio_em_inicio=2025-11-01&inicio_em_fim=2025-11-30
Authorization: Bearer <ACCESS_TOKEN>
```

---

### `POST /api/sessoes-atividade/`  *(requer Bearer)*

Cria uma nova sessão para o usuário logado.

**Body exemplo (corrida):**

```json
{
  "modalidade": "corrida",
  "inicio_em": "2025-11-19T08:30:00Z",
  "duracao_seg": 1800,
  "calorias": 300,
  "observacoes": "Corrida leve na orla"
}
```

O campo `usuario` é ignorado no body e definido automaticamente pelo backend.

---

### Regras de DELETE de sessão

`DELETE /api/sessoes-atividade/{id}/`:

* **Bloqueia** a exclusão se existirem:

  * métricas de corrida
  * métricas de ciclismo
  * séries de musculação
  * marcações de hábito associadas
* Retorna mensagem explicando que é necessário remover/ajustar esses dados antes.

Se não houver vínculos, exclui e retorna:

```json
{
  "detail": "Sessão excluída com sucesso."
}
```

---

## 🏃 Métricas de Corrida

### `POST /api/metricas-corrida/`  *(requer Bearer)*

Campos:

* `sessao`: ID de uma sessão **do usuário logado** e **modalidade = corrida**
* `distancia_km`: número ≥ 0
* `ritmo_medio_seg_km`: inteiro ≥ 0 (segundos por km)
* `fc_media`: inteiro (freq. cardíaca média)

**Regras de validação:**

* sessão deve pertencer ao usuário autenticado
* sessão deve ter `modalidade = corrida`

---

## 🚴 Métricas de Ciclismo

### `POST /api/metricas-ciclismo/`  *(requer Bearer)*

Campos:

* `sessao`: ID de sessão do usuário e `modalidade = ciclismo`
* `distancia_km`: número ≥ 0
* `velocidade_media_kmh`: número ≥ 0
* `fc_media`: inteiro

Mesmas regras de validação de dono e modalidade.

---

## 🏋️‍♂️ Séries de Musculação

### Modelo: `SerieMusculacao`

Campos:

* `sessao`: sessão do usuário, com `modalidade = musculacao`
* `exercicio`: ID de um exercício do catálogo
* `ordem_serie`: inteiro ≥ 1 (opcional na criação)
* `repeticoes`: inteiro ≥ 0 (opcional)
* `carga_kg`: número ≥ 0 (opcional)

### Regras importantes

* Se **não** for enviada `ordem_serie` no `POST`:

  * O backend calcula automaticamente a próxima ordem para aquela sessão (1, 2, 3, …).
* Não pode haver duas séries com a **mesma sessão** e a **mesma ordem_serie**.
* Ao excluir uma série, as ordens das demais são **reorganizadas** (1, 2, 3, …).

### `GET /api/series-musculacao/`  *(requer Bearer)*

Retorna só séries de sessões do usuário logado.

Filtros:

* `sessao_id=<id>`
* `exercicio_id=<id>`

---

## 🎯 Metas de Hábito

### Modelo: `MetaHabito`

Campos principais:

* `usuario`: automático (user logado)
* `titulo`: string
* `modalidade`: `"corrida" | "ciclismo" | "musculacao"`
* `data_inicio`: `DATE` obrigatório
* `data_fim`: `DATE` opcional
* Alvos opcionais (pelo menos **um** deve existir):

  * `frequencia_semana`
  * `distancia_meta_km`
  * `duracao_meta_min`
  * `sessoes_meta`
* `ativo`: boolean (default `true`)

### Regras de validação

* `data_fim` **não pode ser anterior** a `data_inicio`
* Pelo menos **um alvo** (`frequencia_semana`, `distancia_meta_km`, `duracao_meta_min` ou `sessoes_meta`) deve ser preenchido.

### Soft delete x hard delete

`DELETE /api/metas-habito/{id}/`:

* Se a meta **possui marcações (`marcacoes`)**:

  * Não é apagada.
  * `ativo` é definido como `false`.
  * Mensagem: meta **encerrada/desativada**.
* Se **não possui marcações**:

  * É excluída permanentemente.

---

## ✅ Marcações de Hábito

### Modelo: `MarcacaoHabito`

Campos principais:

* `meta`: ID de uma meta **do próprio usuário**
* `usuario`: automático (user logado)
* `data`: dia da marcação
* `sessao`: (opcional) vincula uma sessão de atividade à marcação
* `concluido`: boolean (default `true`)

### Regras de validação

* `meta.usuario` deve ser o usuário logado.
* Se houver `sessao`, ela também deve ser do usuário logado.
* Existe restrição única `(meta, data)`:

  * Não é permitido ter duas marcações para a mesma meta no mesmo dia.

### `GET /api/marcacoes-habito/`  *(requer Bearer)*

Lista apenas marcações do usuário autenticado.

Filtros:

* `meta_id`
* `data_inicio` (AAAA-MM-DD)
* `data_fim` (AAAA-MM-DD)

---

## 🩺 Health Check

### `GET /healthz/`

Retorna:

```json
{ "status": "ok" }
```

Pode ser usado por orquestradores/monitores para verificar se a app está de pé.

---

## ⚙️ Comportamento de Segurança / Escopo dos Dados

* Todas as entidades “de usuário” (`SessaoAtividade`, `Metricas*`, `SerieMusculacao`, `MetaHabito`, `MarcacaoHabito`) são sempre filtradas para **o usuário autenticado** no `get_queryset`.
* Validações nos serializers garantem que:

  * Usuário não consegue associar métricas nem séries a sessões de outros usuários.
  * Usuário não consegue marcar hábitos que sejam de outra pessoa.
* O catálogo de exercícios (`Exercicio`) é compartilhado, mas apenas listável – pensado para ser um **catálogo de leitura** usado pelo front.

> **Recomendação:** caso exista `UsuarioViewSet` exposto em `/api/usuarios/`, o ideal é:
>
> * ou restringi-lo com `IsAdminUser`
> * ou removê-lo do router e deixar toda a gestão do usuário via `/auth/me/`.

---

## 🧪 Fluxos Comuns (exemplos)

### 1. Criar sessão de corrida + métricas

1. `POST /auth/login/` → obter `access_token`
2. `POST /api/sessoes-atividade/`

   ```json
   {
     "modalidade": "corrida",
     "inicio_em": "2025-11-19T07:00:00Z",
     "duracao_seg": 1800,
     "calorias": 280
   }
   ```
3. `POST /api/metricas-corrida/`

   ```json
   {
     "sessao": 1,
     "distancia_km": 5.2,
     "ritmo_medio_seg_km": 345,
     "fc_media": 150
   }
   ```

---

### 2. Criar sessão de musculação + séries

1. `POST /api/sessoes-atividade/`

   ```json
   {
     "modalidade": "musculacao",
     "inicio_em": "2025-11-19T18:30:00Z",
     "observacoes": "Treino de peito e tríceps"
   }
   ```
2. Buscar exercícios:

   ```http
   GET /api/exercicios/?search=Supino
   ```
3. `POST /api/series-musculacao/`

   ```json
   {
     "sessao": 10,
     "exercicio": 1,
     "repeticoes": 12,
     "carga_kg": 60
   }
   ```

   > `ordem_serie` será preenchido automaticamente (1, 2, 3…).

---

### 3. Criar meta de hábito + marcações

1. `POST /api/metas-habito/`

   ```json
   {
     "titulo": "Correr 3x por semana",
     "modalidade": "corrida",
     "data_inicio": "2025-11-01",
     "frequencia_semana": 3
   }
   ```

2. `POST /api/marcacoes-habito/`

   ```json
   {
     "meta": 5,
     "data": "2025-11-19",
     "concluido": true
   }
   ```
