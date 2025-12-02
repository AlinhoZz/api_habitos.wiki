# 📚 Fitness API – Documentação

API REST para registro e acompanhamento de atividades físicas, metas de hábito e métricas de treino (corrida, ciclismo e musculação).

O foco é permitir que **cada usuário** gerencie **apenas os seus próprios dados**, com segurança, usando **JWT** (access token + refresh token).

---

## 🔧 Stack & Tecnologias

* **Backend:** Django 5 + Django REST Framework
* **Banco de dados:** PostgreSQL
* **Autenticação:** JWT (access token + refresh token)
* **Infra:** Docker + Docker Compose
* **Seed de dados:** carga inicial de exercícios de musculação via scripts SQL em `db/init/`

---

## 🧱 Arquitetura Geral

### App Django (backend)

**Models principais**:

* `Usuario`
* `Exercicio`
* `SessaoAtividade`
* `MetricasCorrida`
* `MetricasCiclismo`
* `SerieMusculacao`
* `MetaHabito`
* `MarcacaoHabito`

> Obs.: os models usam `managed = False`, pois o schema é criado via SQL em `db/init/`.

**Views / ViewSets**:

* Autenticação / usuário:

  * `RegisterView`
  * `LoginView`
  * `RefreshTokenView`
  * `MeView` (dados do usuário logado + update + delete)
  * `ChangePasswordView`
* Domínio:

  * `ExercicioViewSet`
  * `SessaoAtividadeViewSet`
  * `MetricasCorridaViewSet`
  * `MetricasCiclismoViewSet`
  * `SerieMusculacaoViewSet`
  * `MetaHabitoViewSet`
  * `MarcacaoHabitoViewSet`
  * `DashboardResumoView`
* Outros:

  * `UsuarioViewSet` (uso recomendado só para administração)
  * `healthz` (health check simples)

### Banco PostgreSQL

* Inicializado com scripts SQL em `./db/init`:

  * criação das tabelas
  * seed inicial de exercícios (`INSERT INTO exercicios ...`)

---

## 🚀 Como Rodar o Projeto (Docker)

### 1. Pré-requisitos

* Docker
* Docker Compose

### 2. Arquivo `.env`

Na raiz do projeto (mesma pasta do `docker-compose.yml`), criar um `.env` semelhante a:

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

> Ajustar nomes conforme o `settings.py`, se estiver diferente.

### 3. Subir containers

```bash
# Derruba qualquer coisa antiga (inclui volumes)
docker compose down -v

# Sobe o banco (executa scripts de db/init na primeira vez)
docker compose up -d db

# Depois sobe o backend
docker compose up -d web
```

Por padrão:

* Backend: `http://localhost:8000/`
* API: `http://localhost:8000/api/`
* Autenticação: `http://localhost:8000/auth/...`
* Health check: `http://localhost:8000/healthz/`

### 4. Seed de exercícios

O diretório `./db/init` é montado no container Postgres:

```yaml
volumes:
  - ./db/init:/docker-entrypoint-initdb.d:ro
```

Os arquivos `.sql` são executados **apenas na primeira criação do volume**.

Se precisar recriar do zero (incluindo seed):

```bash
docker compose down -v
docker compose up -d db
```

Depois disso, a tabela `exercicios` estará populada e o endpoint `/api/exercicios/` retornará a lista de exercícios de musculação.

---

## 🔐 Autenticação & Tokens (JWT)

A API usa **JWT** com dois tipos de token:

* **Access Token**

  * Usado no header: `Authorization: Bearer <ACCESS_TOKEN>`
  * Duração configurável em `settings.JWT_ACCESS_TOKEN_LIFETIME_MINUTES` (ex.: 60 minutos)
  * Assinado com `settings.JWT_SECRET_KEY` e `settings.JWT_ALGORITHM`
* **Refresh Token**

  * Retornado junto com o access token em `/auth/login/` e `/auth/register/`
  * Duração fixa de **7 dias** (`REFRESH_TOKEN_LIFETIME_DAYS = 7`)
  * Assinado com `settings.SECRET_KEY` (algoritmo `HS256`)
  * Usado para obter um **novo access token** em `/auth/refresh/`

### Fluxo típico no front-end

1. Usuário se registra ou faz login:

   * recebe `access_token` + `refresh_token`.
2. Front guarda:

   * `access_token` (memória, storage seguro, etc.)
   * `refresh_token` (storage mais persistente, com cuidado).
3. Em cada requisição autenticada:

   * enviar `Authorization: Bearer <ACCESS_TOKEN>`.
4. Se a API responder algo como **401 Token expirado**:

   * chamar `POST /auth/refresh/` com o `refresh_token` atual
   * atualizar o `access_token`
   * repetir a requisição original, se necessário.

---

## 📡 Endpoints de Autenticação

### `POST /auth/register/`

Cria um novo usuário e já devolve tokens (login automático).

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

**Resposta (200):** mesmo formato de `/auth/register/`.

Erros possíveis:

* `400` – `"Credenciais inválidas."`

---

### `POST /auth/refresh/`

Gera um **novo access token** a partir de um `refresh_token` válido.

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

Erros possíveis (400):

* `"Refresh token expirado."`
* `"Refresh token inválido: ..."`
* `"Tipo de token inválido para refresh."`
* `"Refresh token sem usuário associado."`
* `"Usuário não encontrado para este refresh token."`

---

### `GET /auth/me/`  *(requer Bearer)*

Retorna os dados do usuário autenticado.

**Header:**

```http
Authorization: Bearer <ACCESS_TOKEN>
```

**Resposta (200):**

```json
{
  "id": 1,
  "nome": "Alisson",
  "email": "alisson@example.com",
  "criado_em": "2025-11-17T23:10:16.486971-03:00"
}
```

---

### `PATCH /auth/me/`  *(requer Bearer)*

Atualiza dados do usuário logado (nome e/ou email).

**Body exemplo:**

```json
{
  "nome": "Novo Nome",
  "email": "novoemail@example.com"
}
```

Validações importantes:

* Email não pode estar em uso por outro usuário (`"Este e-mail já está em uso por outro usuário."`).

**Resposta (200):** usuário atualizado.

---

### `DELETE /auth/me/`  *(requer Bearer)*

Apaga a conta do usuário autenticado.

**Resposta:**

* `204 No Content` (sem corpo).

---

### `PATCH /auth/change-password/`  *(requer Bearer)*

Troca a senha do usuário autenticado.

**Body:**

```json
{
  "senha_atual": "minhasenha123",
  "nova_senha": "novaSenha456",
  "nova_senha_confirmacao": "novaSenha456"
}
```

Validações:

* senha atual deve estar correta
* nova senha **não pode** ser igual à atual
* `nova_senha` e `nova_senha_confirmacao` devem coincidir

Erros comuns:

* `"A senha atual fornecida está incorreta. Não foi possível alterar a senha."`
* `"A nova senha não pode ser igual à senha atual."`
* `"As novas senhas não coincidem."`

**Resposta (200):**

```json
{
  "detail": "Senha alterada com sucesso"
}
```

---

## 👤 Usuários – Endpoint administrativo

### `GET /api/usuarios/` (ModelViewSet completo)

Existe um `UsuarioViewSet` registrado em `/api/usuarios/`. Por padrão ele expõe:

* `GET /api/usuarios/`
* `GET /api/usuarios/{id}/`
* `POST`, `PUT`, `PATCH`, `DELETE` (CRUD completo)

> ⚠️ **Recomendação:** este endpoint é mais voltado para uso administrativo. Em um ambiente de produção, o ideal é:
>
> * protegê-lo com permissão de admin (`IsAdminUser`), **ou**
> * remover esse router e concentrar operações de conta em `/auth/me/`.

---

## 🏋️ Catálogo de Exercícios

### Modelo: `Exercicio`

Campos:

* `id`
* `nome`
* `grupo_muscular`
* `equipamento`

---

### `GET /api/exercicios/`  *(requer Bearer)*

Lista exercícios cadastrados (com seed inicial).

**Query params:**

* `search=` → busca por `nome`, `grupo_muscular` ou `equipamento`.

**Exemplo:**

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
  }
]
```

> Uso típico: o front usa essa lista para montar selects/autocomplete na criação de séries de musculação.

---

### Outros métodos

Como é um `ModelViewSet`, também existem:

* `GET /api/exercicios/{id}/`
* `POST /api/exercicios/`
* `PUT/PATCH /api/exercicios/{id}/`
* `DELETE /api/exercicios/{id}/`

Na prática, costuma ser tratado como catálogo de leitura (**se quiser restringir edição, use permissões de admin**).

---

## 🧍 Sessões de Atividade

### Modelo: `SessaoAtividade`

Campos principais:

* `usuario` – definido automaticamente pelo backend a partir do token
* `modalidade`: `"corrida" | "ciclismo" | "musculacao"`
* `inicio_em`: `datetime`
* `duracao_seg`: inteiro ≥ 0 (opcional)
* `calorias`: inteiro ≥ 0 (opcional)
* `observacoes`: texto (opcional)
* `criado_em`: `datetime` (preenchido automaticamente)

Validações:

* `duracao_seg` não pode ser negativa
* `calorias` não podem ser negativas

---

### `GET /api/sessoes-atividade/`  *(requer Bearer)*

Lista **somente** as sessões do usuário autenticado.

**Filtros suportados:**

* `modalidade=corrida|ciclismo|musculacao`
* `inicio_em_inicio=AAAA-MM-DD`
* `inicio_em_fim=AAAA-MM-DD`
* `search=` → em `modalidade` e `observacoes` (via `SearchFilter` do DRF)

**Exemplo:**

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

O campo `usuario` é **ignorado** no body: o backend sempre usa `request.user`.

---

### `PUT/PATCH /api/sessoes-atividade/{id}/`  *(requer Bearer)*

Atualizam campos da sessão (mantendo o vínculo com o usuário logado).

As mesmas validações de criação são aplicadas (valores não negativos, etc.).

---

### `DELETE /api/sessoes-atividade/{id}/`  *(requer Bearer)*

Regras de negócio:

* A exclusão é **bloqueada** se a sessão tiver:

  * métricas de corrida associadas (`MetricasCorrida`)
  * métricas de ciclismo associadas (`MetricasCiclismo`)
  * séries de musculação associadas (`SerieMusculacao`)
* A exclusão **NÃO é bloqueada** por marcações de hábito (`MarcacaoHabito`):

  * qualquer marcação vinculada a essa sessão é apagada automaticamente.

**Comportamento:**

* Se houver métricas/séries associadas:

  * retorna `400` com uma mensagem explicando que é necessário remover/ajustar esses dados antes.
* Se não houver:

  * apaga as marcações de hábito relacionadas
  * apaga a sessão
  * retorna:

  ```json
  {
    "detail": "Sessão excluída com sucesso."
  }
  ```

---

### 💡 Comportamento automático (sessão → marcações de hábito)

Sempre que uma sessão é **criada ou atualizada** (`POST`, `PUT`, `PATCH` em `/api/sessoes-atividade/`), a API:

1. Descobre metas (`MetaHabito`) do usuário logado que:

   * estão **ativas** (`ativo = true`)
   * têm a mesma `modalidade` da sessão
   * têm período (`data_inicio` / `data_fim`) que inclui a data de `inicio_em` da sessão
2. Para cada meta encontrada, a API:

   * cria uma `MarcacaoHabito` naquele dia, marcada como `concluido=true` e vinculada à sessão, **se ainda não existir**, ou
   * atualiza uma marcação existente para `concluido=true` e associa a sessão, **se a marcação ainda não estava concluída ou não tinha sessão definida**.

Isso permite que metas sejam cumpridas automaticamente quando o usuário registra treinos, sem precisar marcar manualmente todos os dias.

---

## 🏃 Métricas de Corrida

### Modelo: `MetricasCorrida`

Campos:

* `sessao`: ID de uma sessão **do usuário logado** com `modalidade = "corrida"` (OneToOne)
* `distancia_km`: decimal ≥ 0
* `ritmo_medio_seg_km`: inteiro ≥ 0 (segundos por km)
* `fc_media`: inteiro (frequência cardíaca média, opcional)

Validações adicionais:

* `sessao.usuario` deve ser igual ao usuário autenticado
* `sessao.modalidade` deve ser `"corrida"`

---

### `GET /api/metricas-corrida/`  *(requer Bearer)*

Retorna apenas métricas de corrida de sessões do usuário logado.

---

### `POST /api/metricas-corrida/`  *(requer Bearer)*

Cria métricas para uma sessão de corrida do usuário.

**Body exemplo:**

```json
{
  "sessao": 1,
  "distancia_km": 5.2,
  "ritmo_medio_seg_km": 345,
  "fc_media": 150
}
```

---

### `PUT/PATCH/DELETE /api/metricas-corrida/{sessao_id}/`  *(requer Bearer)*

Atualizam ou removem as métricas da sessão informada, sempre garantindo que a sessão pertença ao usuário autenticado.

---

## 🚴 Métricas de Ciclismo

### Modelo: `MetricasCiclismo`

Campos:

* `sessao`: ID de uma sessão do usuário logado com `modalidade = "ciclismo"` (OneToOne)
* `distancia_km`: decimal ≥ 0
* `velocidade_media_kmh`: decimal ≥ 0
* `fc_media`: inteiro (opcional)

Validações:

* `sessao.usuario` deve ser igual ao usuário logado
* `sessao.modalidade` deve ser `"ciclismo"`

---

### `GET /api/metricas-ciclismo/`  *(requer Bearer)*

Retorna apenas métricas de ciclismo de sessões do usuário autenticado.

---

### `POST /api/metricas-ciclismo/`  *(requer Bearer)*

Cria métricas para uma sessão de ciclismo do usuário.

**Body exemplo:**

```json
{
  "sessao": 2,
  "distancia_km": 25.0,
  "velocidade_media_kmh": 27.3,
  "fc_media": 140
}
```

---

### `PUT/PATCH/DELETE /api/metricas-ciclismo/{sessao_id}/`  *(requer Bearer)*

Mesma ideia do endpoint de corrida, porém para ciclismo.

---

## 🏋️‍♂️ Séries de Musculação

### Modelo: `SerieMusculacao`

Campos:

* `id`
* `sessao`: sessão do usuário com `modalidade = "musculacao"`
* `exercicio`: ID de um exercício do catálogo
* `ordem_serie`: inteiro ≥ 1 (opcional ao criar)
* `repeticoes`: inteiro ≥ 0 (opcional)
* `carga_kg`: decimal ≥ 0 (opcional)

Validações:

* a sessão deve pertencer ao usuário autenticado
* a sessão deve ter `modalidade = "musculacao"`
* não pode haver duas séries com a mesma `sessao` e `ordem_serie`
* `ordem_serie` deve ser ≥ 1 (quando informado)

### Comportamento automático da ordem

* Se **não for enviada** `ordem_serie` no `POST`:

  * o backend calcula automaticamente a próxima ordem para aquela sessão (`1, 2, 3, ...`).

### Reordenação após DELETE

Ao excluir uma série:

* as séries restantes daquela sessão são reorganizadas com ordens consecutivas:

  * `1, 2, 3, ...` (sem “buracos” de ordem).

---

### `GET /api/series-musculacao/`  *(requer Bearer)*

Retorna apenas séries de sessões que pertencem ao usuário logado.

**Filtros:**

* `sessao_id=<id>`
* `exercicio_id=<id>`
* `search=` → nome do exercício (via `exercicio__nome`)

---

### `POST /api/series-musculacao/`  *(requer Bearer)*

Cria uma série para uma sessão de musculação do usuário.

**Body exemplo:**

```json
{
  "sessao": 10,
  "exercicio": 1,
  "repeticoes": 12,
  "carga_kg": 60
}
```

> `ordem_serie` será atribuída automaticamente (`1`, depois `2`, etc).

---

### `PUT/PATCH/DELETE /api/series-musculacao/{id}/`  *(requer Bearer)*

* Atualizam ou removem séries da sessão, sempre respeitando:

  * dono da sessão
  * modalidade musculação
  * unicidade de `ordem_serie` dentro da sessão.

---

## 🎯 Metas de Hábito

### Modelo: `MetaHabito`

Campos principais:

* `id`
* `usuario`: automático (usuário logado)
* `titulo`: string
* `modalidade`: `"corrida" | "ciclismo" | "musculacao"`
* `data_inicio`: `DATE` (obrigatório)
* `data_fim`: `DATE` (opcional)
* Alvos possíveis (pelo menos **um** deve existir):

  * `frequencia_semana`
  * `distancia_meta_km`
  * `duracao_meta_min`
  * `sessoes_meta`
* `ativo`: boolean (default `true`)
* `criado_em`: datetime

### Regras de validação

* Campos numéricos não podem ser negativos.
* `data_fim` **não pode ser anterior** a `data_inicio`.
* Pelo menos um dos campos-alvo (`frequencia_semana`, `distancia_meta_km`, `duracao_meta_min`, `sessoes_meta`) deve ser preenchido.

---

### `GET /api/metas-habito/`  *(requer Bearer)*

Lista metas do usuário logado.

**Comportamento padrão:**

* sem query param → retorna **apenas metas ativas** (`ativo = true`).

**Filtro:**

* `ativo=false` ou `ativo=0` → retorna apenas metas **inativas**.

---

### `POST /api/metas-habito/`  *(requer Bearer)*

Cria uma nova meta de hábito para o usuário autenticado.

**Body exemplo:**

```json
{
  "titulo": "Correr 3x por semana",
  "modalidade": "corrida",
  "data_inicio": "2025-11-01",
  "frequencia_semana": 3
}
```

---

### `PUT/PATCH /api/metas-habito/{id}/`  *(requer Bearer)*

Atualiza uma meta existente do usuário.

Regra especial:

* se a meta for atualizada com `ativo=true` e **não vier `data_fim` no payload**, o backend:

  * mantém/força `data_fim = null`, reabrindo a meta.

---

### Soft delete x Hard delete (DELETE meta)

`DELETE /api/metas-habito/{id}/`:

* Se a meta **possui marcações (`MarcacaoHabito`)**:

  * a meta **não é apagada**;
  * `ativo` é definido como `false` (meta encerrada/desativada);
  * mensagem: `"Meta encerrada (desativada), pois já possui um histórico de marcações."`.
* Se a meta **não possui marcações**:

  * é excluída permanentemente;
  * mensagem: `"Meta permanentemente excluída, pois não possuía histórico."`.

---

### `PATCH /api/metas-habito/{id}/encerrar/`  *(requer Bearer)*

Encerra uma meta sem deletá-la.

Comportamento:

* `ativo = false`
* se `data_inicio` for `null` **ou** `hoje >= data_inicio`, então:

  * `data_fim = hoje`

Resposta (200): meta atualizada (usa `MetaHabitoSerializer`).

---

### `GET /api/metas-habito/{id}/historico/`  *(requer Bearer)*

Retorna o histórico de marcações (`MarcacaoHabito`) da meta.

**Query params opcionais:**

* `data_inicio` (AAAA-MM-DD)
* `data_fim` (AAAA-MM-DD)

Resposta: lista de marcações ordenadas por data (usa `MarcacaoHabitoSerializer`).

---

### `GET /api/metas-habito/{id}/streaks/`  *(requer Bearer)*

Calcula:

* `streak_atual`: sequência atual de dias consecutivos com a meta concluída, considerando hoje e ontem.
* `streak_maximo`: maior sequência histórica de dias consecutivos concluídos.

**Resposta (200):**

```json
{
  "streak_atual": 4,
  "streak_maximo": 10
}
```

---

## ✅ Marcações de Hábito

### Modelo: `MarcacaoHabito`

Campos:

* `id`
* `meta`: ID de uma meta que **pertence ao usuário logado**
* `usuario`: automático (usuário autenticado)
* `data`: dia da marcação (`DATE`)
* `sessao`: (opcional) sessão de atividade vinculada
* `concluido`: boolean (default `true`)
* `criado_em`: datetime

Validações:

* `meta.usuario` deve ser o usuário autenticado.
* Se `sessao` for informada, ela deve pertencer ao usuário autenticado.
* Restrição de unicidade `(meta, data)`:

  * não é permitido ter duas marcações para a mesma meta no mesmo dia.

---

### `GET /api/marcacoes-habito/`  *(requer Bearer)*

Lista apenas marcações do usuário logado.

**Filtros:**

* `meta_id`
* `data_inicio` (AAAA-MM-DD)
* `data_fim` (AAAA-MM-DD)

Datas inválidas retornam erro de validação (400).

---

### `POST /api/marcacoes-habito/`  *(requer Bearer)*

Cria uma marcação de hábito manualmente.

**Body exemplo:**

```json
{
  "meta": 5,
  "data": "2025-11-19",
  "concluido": true
}
```

Se for criado manualmente e depois o usuário registrar uma sessão naquela data (e modalidade compatível), o processo automático pode associar a `sessao` a essa marcação.

---

### `PUT/PATCH/DELETE /api/marcacoes-habito/{id}/`  *(requer Bearer)*

Permitem editar ou remover marcações do próprio usuário, respeitando as validações acima.

---

## 📊 Resumo de Treinos – Dashboard

### `GET /api/dashboard/resumo/`  *(requer Bearer)*

Retorna um resumo agregado dos treinos do usuário autenticado em um período recente.

**Query params:**

* `dias` (opcional, inteiro):

  * número de dias para trás a partir de agora.
  * default: `30`
  * se for menor que 1 ou inválido, também cai em `30`.

**Exemplo:**

```http
GET /api/dashboard/resumo/?dias=7
Authorization: Bearer <ACCESS_TOKEN>
```

**Resposta (200):**

```json
{
  "periodo_dias": 7,
  "total_sessoes": 5,
  "duracao_total_segundos": 8400,
  "calorias_totais": 2300,
  "por_modalidade": {
    "corrida": {
      "sessoes": 3,
      "distancia_total_km": 21.5,
      "ritmo_medio": 340.2
    },
    "ciclismo": {
      "sessoes": 1,
      "distancia_total_km": 25.0,
      "velocidade_media": 27.3
    },
    "musculacao": {
      "sessoes": 1,
      "series_totais": 18
    }
  }
}
```

---

## 🩺 Health Check

### `GET /healthz/`

Endpoint simples para verificar se a aplicação está no ar.

**Resposta (200):**

```json
{ "status": "ok" }
```

Usado por orquestradores/monitores (ex.: k8s, load balancer, etc.).

---

## ⚙️ Comportamento de Segurança / Escopo dos Dados

* Todas as entidades ligadas ao usuário (`SessaoAtividade`, `MetricasCorrida`, `MetricasCiclismo`, `SerieMusculacao`, `MetaHabito`, `MarcacaoHabito`) são **sempre filtradas** para o **usuário autenticado** no `get_queryset`.
* Os serializers fazem validações extras para garantir que:

  * o usuário **não consegue**:

    * registrar métricas (corrida/ciclismo) em sessões de outros usuários;
    * criar séries de musculação em sessões de outros usuários;
    * marcar hábitos (`MarcacaoHabito`) de metas que não são suas;
    * vincular uma marcação a uma sessão que não é sua.
* O catálogo de exercícios (`Exercicio`) é compartilhado, mas:

  * requer autenticação para leitura;
  * é pensado principalmente como **catálogo de leitura** utilizado pelo front.
* Gestão de conta:

  * endpoints voltados para o próprio usuário:

    * `/auth/me/`
    * `/auth/change-password/`
    * `/auth/register/`
    * `/auth/login/`
  * endpoint `/api/usuarios/` existe, mas é recomendado uso só administrativo (restrito).

---

## 🧪 Fluxos Comuns

### 1. Criar sessão de corrida + métricas

1. Login:

   ```http
   POST /auth/login/
   ```

2. Criar sessão:

   ```http
   POST /api/sessoes-atividade/
   Authorization: Bearer <ACCESS_TOKEN>
   Content-Type: application/json

   {
     "modalidade": "corrida",
     "inicio_em": "2025-11-19T07:00:00Z",
     "duracao_seg": 1800,
     "calorias": 280,
     "observacoes": "Corrida leve na orla"
   }
   ```

3. Criar métricas da corrida:

   ```http
   POST /api/metricas-corrida/
   Authorization: Bearer <ACCESS_TOKEN>
   Content-Type: application/json

   {
     "sessao": 1,
     "distancia_km": 5.2,
     "ritmo_medio_seg_km": 345,
     "fc_media": 150
   }
   ```

---

### 2. Criar sessão de musculação + séries

1. Criar sessão:

   ```http
   POST /api/sessoes-atividade/
   Authorization: Bearer <ACCESS_TOKEN>
   Content-Type: application/json

   {
     "modalidade": "musculacao",
     "inicio_em": "2025-11-19T18:30:00Z",
     "observacoes": "Treino de peito e tríceps"
   }
   ```

2. Buscar exercício:

   ```http
   GET /api/exercicios/?search=Supino
   Authorization: Bearer <ACCESS_TOKEN>
   ```

3. Criar série:

   ```http
   POST /api/series-musculacao/
   Authorization: Bearer <ACCESS_TOKEN>
   Content-Type: application/json

   {
     "sessao": 10,
     "exercicio": 1,
     "repeticoes": 12,
     "carga_kg": 60
   }
   ```

   > `ordem_serie` será atribuída automaticamente (`1`, depois `2`, etc).

---

### 3. Criar meta de hábito + marcações

1. Criar meta:

   ```http
   POST /api/metas-habito/
   Authorization: Bearer <ACCESS_TOKEN>
   Content-Type: application/json

   {
     "titulo": "Correr 3x por semana",
     "modalidade": "corrida",
     "data_inicio": "2025-11-01",
     "frequencia_semana": 3
   }
   ```

2. Criar marcação manual (opcional):

   ```http
   POST /api/marcacoes-habito/
   Authorization: Bearer <ACCESS_TOKEN>
   Content-Type: application/json

   {
     "meta": 5,
     "data": "2025-11-19",
     "concluido": true
   }
   ```

3. Registrar uma sessão de corrida na mesma data e modalidade:

   * a API pode marcar a meta automaticamente como concluída naquele dia e vincular a `sessao`.

---

### 4. Atualizar dados do usuário e senha

* Atualizar nome/email:

  ```http
  PATCH /auth/me/
  Authorization: Bearer <ACCESS_TOKEN>

  {
    "nome": "Novo Nome",
    "email": "novoemail@example.com"
  }
  ```

* Trocar senha:

  ```http
  PATCH /auth/change-password/
  Authorization: Bearer <ACCESS_TOKEN>

  {
    "senha_atual": "minhasenha123",
    "nova_senha": "novaSenha456",
    "nova_senha_confirmacao": "novaSenha456"
  }
  ```
