# Subir a Mantora em contêiner

Dois caminhos para o mesmo sistema: **Docker Compose**, para rodar na máquina, e
**Kubernetes**, para rodar no cluster local do Docker Desktop ou do minikube. As duas imagens
da aplicação são as mesmas nos dois casos.

Antes de qualquer coisa: o Docker Desktop precisa estar rodando.

## O que há neste repositório

Este repositório é só a infraestrutura. O código da aplicação não está aqui.

```
compose/        Docker Compose: 14 serviços, para rodar na máquina
k8s/base/       Manifestos Kubernetes, montados por kustomize (35 recursos)
grafana/        Painéis, provisionamento, pontos de contato e regras de alerta
prometheus/     Configuração de coleta
imagens/        Cópias dos dois Dockerfile — veja imagens/README.md
kustomization.yaml   O ponto de entrada: kubectl apply -k .
```

O código da aplicação vive em dois repositórios no GitLab:

- `gitlab.com/mantora/mantora-backend` — a API e o worker (.NET 9)
- `gitlab.com/mantora/mantora-app` — o frontend (Next.js)

Os dois `Dockerfile` em `imagens/` são cópias dos que moram junto do código. Estão aqui para
que este repositório descreva um sistema que alguém consegue construir, e não só orquestrar.
O preço — duas cópias que podem divergir — está registrado em `imagens/README.md`.

**Nenhum segredo está versionado.** O `compose/.env` é ignorado pelo git porque carrega a
`SUPABASE_SERVICE_ROLE_KEY`, credencial de administrador do projeto Supabase. Para rodar,
copie o exemplo e preencha:

```bash
cp compose/.env.example compose/.env
```

---

## O desenho, em um parágrafo

Tudo entra por um endereço só. O frontend é construído com `NEXT_PUBLIC_API_URL=/api/v1` — um
caminho relativo — então o navegador pede tudo ao mesmo host que serviu a página, e quem desvia
`/api/v1` e `/hubs` para a API é o proxy: Caddy no Compose, Ingress no cluster. É isso que faz
uma única imagem do frontend valer em `localhost`, na rede local e no cluster, e é isso que
elimina o CORS — não existe mais origem cruzada para permitir.

A API roda em duas réplicas; as filas e os horários rodam num processo separado, com uma
réplica. São a mesma imagem, com `Workers__Habilitados` invertido. A separação existe porque o
`AutomationWorker` não tem trava distribuída: com duas réplicas processando a mesma fila, a
mesma automação rodaria duas vezes.

As migrações não são aplicadas no arranque da API. Quem aplica é um passo próprio — o serviço
`migrate` no Compose, um `Job` no cluster — que roda o `efbundle`, um executável gerado durante
o build da imagem com as 60 migrações dentro.

---

## Docker Compose

```bash
cd deploy/compose
cp .env.example .env
# edite o .env: SUPABASE_ANON_KEY e SUPABASE_SERVICE_ROLE_KEY não têm padrão
docker compose up -d --build
```

O primeiro build leva alguns minutos: compila a solução .NET, gera o pacote de migrações e
constrói o frontend.

| Onde | Endereço |
|---|---|
| Mantora | http://localhost:8080 |
| Grafana | http://localhost:3001 |
| Prometheus | http://localhost:9090 |
| Caixa de e-mail (alertas) | http://localhost:1080 |
| cAdvisor | http://localhost:8081 |
| Postgres | `localhost:5433` |

As portas de host foram escolhidas para **não colidir** com o ambiente de desenvolvimento: 3000,
5093, 7880-7882 e 7443 continuam livres. O `subir.ps1` e este Compose podem rodar ao mesmo
tempo.

### O que esperar

```bash
docker compose ps          # tudo healthy; `migrate` em "exited (0)"
docker compose logs migrate   # as migrações aplicadas, uma a uma
```

Se a API ficar reiniciando, quase sempre é segredo faltando no `.env`: o cofre de credenciais
derruba o arranque de propósito quando `INTEGRATIONS_MASTER_KEYS` não abre, e os três serviços
do LiveKit lançam no construtor se as chaves deles faltarem. `docker compose logs api` diz qual.

### Voz

O LiveKit **não** sobe aqui: ele continua no compose do backend, como já era
(`mantora-backend/mantora-backend/docker-compose.yml`), porque WebRTC em contêiner orquestrado
exige rede de host e uma faixa de UDP, e isso não acrescenta nada ao que este deployment se
propõe a mostrar.

Para ter chamada funcionando junto:

```bash
cd ../../mantora-backend/mantora-backend
docker compose up -d livekit
```

Uma ressalva honesta: o webhook de presença na sala continua apontando para a porta 5093 em
`livekit.yaml`, que é o endereço do ambiente de desenvolvimento. Entrar e sair da chamada
funciona; o registro de **quem** esteve na sala só chega se esse endereço for apontado para
`http://host.docker.internal:8080/api/v1/livekit/webhook`. Não mexi no arquivo para não quebrar
o fluxo do `subir.ps1`.

### Rodar a suíte de testes contra este banco

Os testes de integração precisam de um Postgres de verdade — eles criam um schema
descartável e aplicam as 60 migrações. Agora existe um local:

```bash
export MANTORA_TEST_DB="Host=localhost;Port=5433;Database=mantora;Username=mantora;Password=mantora_local"
cd ../../mantora-backend/mantora-backend/Mantora
dotnet test
```

---

## Kubernetes

Precisa de um controlador de Ingress, que nenhum dos dois clusters locais traz ligado:

```bash
# minikube
minikube addons enable ingress

# Docker Desktop: a versao abaixo e a que foi verificada contra o Kubernetes v1.32.2 que
# o Docker Desktop provisiona. Baixe e confira antes de aplicar, em vez de mandar o
# kubectl ler a URL direto -- e YAML de terceiro entrando no seu cluster.
curl -fsSLO https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.1/deploy/static/provider/cloud/deploy.yaml
kubectl apply -f deploy.yaml
kubectl wait -n ingress-nginx --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=360s
```

E de `mantora.local` apontando para o cluster, no arquivo `hosts`:

```
127.0.0.1  mantora.local grafana.mantora.local prometheus.mantora.local email.mantora.local
```

### Construir e carregar as imagens

O cluster local não baixa `mantora/api:dev` de registro nenhum — a imagem é construída na
máquina. Por isso todos os pods usam `imagePullPolicy: IfNotPresent`.

```bash
# da raiz do repositório
docker build -t mantora/api:dev mantora-backend/mantora-backend/Mantora
docker build -t mantora/web:dev --build-arg NEXT_PUBLIC_API_URL=/api/v1 mantora-frontend/mantora-app
```

No **Docker Desktop** isso basta: o cluster vê as imagens do daemon local. No **minikube** é
preciso carregá-las:

```bash
minikube image load mantora/api:dev
minikube image load mantora/web:dev
```

### Aplicar

```bash
kubectl apply -k deploy
```

O ponto de entrada é `deploy/`, e não `deploy/k8s/base`. O motivo está escrito em
`deploy/kustomization.yaml`: o kustomize só lê arquivos de dentro da pasta onde o kustomization
está, e os painéis do Grafana vivem em `deploy/grafana/` — a mesma cópia que o Compose usa.
Apontar para `k8s/base` exigiria duplicar os painéis.

**Antes de usar de verdade, troque os segredos.** `deploy/k8s/base/10-config.yaml` tem um
`Secret` com valores de exemplo, versionado de propósito para documentar quais chaves existem.
A lista está completa: qualquer uma faltando não dá erro de configuração, dá
`CrashLoopBackOff`.

### O que esperar

```bash
kubectl -n mantora get pods
# mantora-migracao-xxxxx          0/1   Completed
# mantora-postgres-0              1/1   Running
# mantora-redis-xxxxxxxxx-xxxxx   1/1   Running
# mantora-api-xxxxxxxxx-xxxxx     1/1   Running   (duas)
# mantora-worker-xxxxxxxxx-xxxxx  1/1   Running
# mantora-web-xxxxxxxxx-xxxxx     1/1   Running   (duas)
# mantora-prometheus / grafana / mailpit / exportadores
```

| Onde | Endereço |
|---|---|
| Mantora | http://mantora.local |
| Grafana | http://grafana.mantora.local |
| Prometheus | http://prometheus.mantora.local |
| Caixa de e-mail | http://email.mantora.local |

---

## Observabilidade

### O que é coletado

**Da aplicação**, em `/metrics` de cada pod da API e do worker:

- `http_requests_received_total` e `http_request_duration_seconds` — taxa, código e latência por
  rota, do `prometheus-net`.
- As métricas internas do ASP.NET Core, do Kestrel, do SignalR e do runtime, pela ponte do
  `MeterAdapter`.
- As métricas do próprio produto, escritas no código em
  `Mantora.Application/Common/Observability/MetricasDaMantora.cs`: itens de trabalho movidos,
  mensagens enviadas, tentativas de login por desfecho, automações por desfecho e entregas de
  webhook por desfecho.

`/metrics` não aparece em nenhuma regra do Caddy nem do Ingress. Quem lê é o Prometheus, de
dentro da rede: publicá-lo entregaria nomes de rota, volume de uso e versão do runtime a quem
só pediu a tela de login.

**Dos contêineres**, pelo cAdvisor: CPU, memória, rede e reinícios, sem a aplicação precisar
colaborar. No Compose ele sobe como serviço; no Kubernetes já vem no kubelet.

**Das dependências**, pelos exportadores de Postgres e Redis.

### Os painéis

Dois, provisionados por arquivo — estão no repositório e sobem junto, em
`deploy/grafana/dashboards/`:

- **Mantora · Aplicação** — taxa, erro e latência, mais os contadores de domínio.
- **Mantora · Infraestrutura** — contêineres, Postgres e Redis.

Os painéis são somente leitura de propósito (`allowUiUpdates: false`). Sem isso, alguém edita
na tela, o arquivo não muda, e a próxima subida descarta o trabalho sem avisar.

### Os alertas

Ficam no Grafana, e não no Prometheus, porque é o Grafana que notifica — regra avaliada pelo
Prometheus precisaria de um Alertmanager no meio para virar e-mail. Um lugar só evita o pior
resultado possível: duas definições do mesmo alerta discordando sobre quando acender.

Oito regras, em `deploy/grafana/provisioning/alerting/regras.yml`: alvo fora, Postgres fora,
Redis fora, erro 5xx acima de 5%, p95 acima de 1s, automação esgotando tentativas, webhook
abandonado e contêiner reiniciando ou perto do limite de memória.

Todas enviam e-mail para o Mailpit, que é uma caixa de entrada de mentira rodando ao lado. É o
que torna o alerta demonstrável sem depender de conta de provedor.

### Ver um alerta disparar

```bash
# Compose
docker compose stop api
# espere ~1 min, depois:
#   Grafana > Alerting > Alert rules  -> "Alvo fora do ar" em Firing
#   http://localhost:1080             -> o e-mail
docker compose start api

# Kubernetes
kubectl -n mantora scale deploy/mantora-api --replicas=0
kubectl -n mantora scale deploy/mantora-api --replicas=2
```

---

## Limites conhecidos

Vale dizer antes que alguém descubra na demonstração.

**Presença é por processo.** O Redis entrou como cache e como backplane do SignalR, e é o
backplane que permite as duas réplicas da API: um evento publicado por qualquer uma alcança
quem está conectado a qualquer outra. Mas backplane distribui *evento*, não *estado* — e
`PresenceTracker`, `ChannelViewerTracker` e `VoiceRoomTracker` continuam em `ConcurrentDictionary`
na memória de cada processo. Com duas réplicas, "quem está online" e "quem está vendo o canal"
respondem parcialmente: cada processo conhece só as próprias conexões. Mensagem, notificação e
tudo que passa por evento estão corretos. Migrar os três trackers para o Redis é o passo que
fecha isso, e é trabalho de aplicação, não de infraestrutura.

**O worker não escala.** `replicas: 1` em `41-worker.yaml` é trava, não provisório: o
`AutomationWorker` não tem trava distribuída. A coluna `locked_until` já existe na tabela, mas o
`FOR UPDATE SKIP LOCKED` não foi escrito.

**O banco nasce vazio.** As migrações criam o esquema e semeiam os seis papéis de sistema, mas
os dados que estão hoje no Postgres do Supabase ficam lá. Para a demonstração, criar conta nova
resolve. Para trazer os dados, é um `pg_dump` restaurado no contêiner.

**Identidade e arquivos continuam no Supabase.** O banco virou contêiner; login, cadastro e os
quatro baldes de upload não. É o que as três variáveis `SUPABASE_*` ligam.

**As credenciais já expostas continuam válidas.** Este deployment tira as credenciais do
`appsettings.Development.json` e as põe em `Secret` e variável de ambiente, que é o que o
relatório de segurança recomenda. Mas a chave que já vazou naquele arquivo só deixa de valer
quando for rotacionada no painel do Supabase — e isso é uma ação fora daqui.

## O que foi verificado rodando, e o que não foi

Esta seção existe porque "o YAML está escrito" e "isso funciona" são afirmações diferentes, e a
diferença entre as duas já esconde dois defeitos que só apareceram ao executar — ambos
descritos abaixo.

### Verificado em execução, no Compose

| O que | Como se sabe |
| --- | --- |
| As duas imagens constroem | `mantora/api:dev` 574 MB, `mantora/web:dev` 411 MB |
| O `standalone` do Next funcionou | 10 pacotes em `node_modules`, 51 MB — não os ~700 MB do completo |
| A URL da API não vazou absoluta | `/api/v1` embutido nos chunks; nenhum `api:8080` nem `localhost:5093` |
| O `efbundle` roda sem SDK | EF Core 9.0.5 responde dentro da imagem de runtime |
| As migrações aplicam | 61 tabelas e 60 migrações no banco; reaplicar sai `exited (0)` sem refazer nada |
| A semente dos papéis | 6 papéis de sistema: 3 de escopo Space, 3 de Workspace |
| Origem única | `/` → 307, `/login` → 200, `/api/v1/workspaces` → 401, `/metrics` não publicado |
| As sondas | `/health/live` → 200 e `/health/ready` → `Healthy` (Postgres e Redis alcançáveis) |
| A coleta | 8 de 8 alvos UP no Prometheus, API e worker separados pelo rótulo `papel` |
| A suíte de testes | 594 testes, 0 falhas, contra o Postgres deste Compose na porta 5433 |
| O alerta de ponta a ponta | `node-exporter` derrubado de verdade → `[FIRING]` e, ao voltar, `[RESOLVED]` no Mailpit |

### Dois defeitos que só a execução revelou

**Os nomes das métricas saíam com o prefixo em dobro.** O exportador monta a série juntando o
nome do medidor ao do instrumento. Com o medidor `Mantora` e instrumentos chamados
`mantora.login.tentativas`, o resultado era `mantora_mantora_login_tentativas`, e todo painel e
alerta da aplicação voltava vazio. Os instrumentos perderam o prefixo. Também não existe sufixo
`_total`: o adaptador exporta contador como `gauge`, monotônico, e `rate()` segue válido.

**As três regras de disponibilidade nunca podiam disparar.** Estavam escritas como `up == 0`
com limiar "maior que 0". Em PromQL o `== 0` é filtro, não teste: devolve a série valendo 0, e
0 nunca é maior que 0. Alvo fora do ar produzia exatamente o valor que a condição descartava.
Agora a expressão é a métrica crua com limiar `lt 1`. Valia para `up`, `pg_up` e `redis_up` —
as três mais importantes do conjunto.

### Verificado em execução, no Kubernetes

Aplicado num cluster de verdade — o do Docker Desktop, Kubernetes **v1.32.2** — com
`ingress-nginx` v1.12.1. Os 35 recursos sobem, e a aplicação responde pelo Ingress exatamente
como no Compose:

| O que | Como se sabe |
| --- | --- |
| Os 35 recursos aplicam | `kubectl apply -k deploy` sem um erro |
| As imagens locais são encontradas | Nenhum pod em `ImagePullBackOff`, com `IfNotPresent` e sem registro |
| O Job de migração | `Completed`; o banco do cluster tem 61 tabelas, 60 migrações, 6 papéis |
| **As duas réplicas de cada** | API e web com 2 endpoints `ready` cada no Service |
| Origem única pelo Ingress | `/` → 307, `/login` → 200, `/api/v1/workspaces` → 401 |
| Observabilidade pelo Ingress | Grafana, Prometheus e Mailpit → 200 nos seus próprios hosts |
| A coleta | 8 de 8 alvos UP, com as duas réplicas raspadas em separado e `papel` distinguindo api de worker |
| Métrica por contêiner | 12 pods com CPU e memória — aqui o cAdvisor **funciona**, ao contrário do Compose |

### Mais três defeitos que só o cluster revelou

**A API esperaria para sempre, por dois motivos somados.** O init container testava
`select 1 from __EFMigrationsHistory` sem aspas, e o Postgres dobra identificador sem aspas
para minúsculas — procurava `__efmigrationshistory` e nunca achava. E, pior, a lista de
variáveis tinha `ALVO` **antes** de `POSTGRES_PASSWORD`: o Kubernetes só expande `$(VAR)` com
o que foi declarado antes, então a senha chegava como os 20 caracteres literais
`$(POSTGRES_PASSWORD)`. O `2>&1` do laço escondia o `password authentication failed`, de modo
que "a migração não acabou" e "a senha está errada" imprimiam a mesma linha. O laço agora
mostra o erro do `psql` a cada dez tentativas.

**Os ConfigMaps do Grafana nasciam em `default`.** O `namespace: mantora` estava declarado só
em `k8s/base/kustomization.yaml`, mas o `configMapGenerator` dos painéis mora no kustomization
raiz — e o transformador de um não alcança o que o outro gera. O pod do Grafana ficava preso em
`ContainerCreating` com `configmap not found`.

**O alvo do cAdvisor voltava 403.** Faltava `nodes/proxy` no ClusterRole do Prometheus. A
coleta vai pelo proxy do apiserver (`/api/v1/nodes/<nó>/proxy/metrics/cadvisor`), e esse
caminho exige o subrecurso `proxy`; `nodes/metrics` só bastaria falando direto com o kubelet.

### Limite conhecido: métrica por contêiner no Docker Desktop

Seis painéis do painel de Infraestrutura e os dois alertas de contêiner ficam vazios nesta
máquina. O motivo está comentado em `compose/docker-compose.yml`, junto ao serviço do cAdvisor:
com o snapshotter do containerd ligado, o diretório que o cAdvisor usa para identificar cada
contêiner não existe, e ele descarta todos. Num host com o driver clássico, e no Kubernetes,
esses painéis enchem.
