# As imagens

Estes dois `Dockerfile` são **cópias**. O original de cada um vive junto do código que ele
constrói, porque é lá que precisa estar para o `docker build` funcionar:

| Cópia aqui | Original |
| --- | --- |
| `api/Dockerfile` | `mantora-backend/mantora-backend/Mantora/Dockerfile` (GitLab: `mantora/mantora-backend`) |
| `web/Dockerfile` | `mantora-frontend/mantora-app/Dockerfile` (GitLab: `mantora/mantora-app`) |

Estão duplicados aqui por um motivo honesto: sem eles este repositório descreveria como
orquestrar duas imagens que ninguém consegue construir, e o `docker build` citado no README da
raiz apontaria para pastas inexistentes. O preço é conhecido — **duas cópias divergem**. Se
alterar um `Dockerfile`, altere os dois lados.

O código da aplicação em si não está aqui. Ele fica nos dois repositórios do GitLab acima.

## Construir

O contexto de build é a pasta do código, não esta. Da raiz do projeto completo:

```bash
docker build -t mantora/api:dev mantora-backend/mantora-backend/Mantora
docker build -t mantora/web:dev --build-arg NEXT_PUBLIC_API_URL=/api/v1 mantora-frontend/mantora-app
```

## O que cada um resolve

**`api/Dockerfile`** — compila em multi-stage e, no estágio de build, roda
`dotnet ef migrations bundle` para empacotar as 60 migrações num executável autocontido
(`efbundle`). Isso é o que permite aplicar o esquema no cluster sem SDK nem `dotnet-ef` no
runtime: a imagem final é `aspnet:9.0`, não `sdk:9.0`.

**`web/Dockerfile`** — usa a saída `standalone` do Next, que leva só as dependências de fato
alcançadas pelo código: 10 pacotes e 51 MB, em vez dos quase 700 MB do `node_modules` completo.
O `NEXT_PUBLIC_API_URL` é `ARG` e não variável de runtime porque o Next embute esse valor nos
bundles em tempo de build — por isso ele vale `/api/v1`, relativo, e a origem única funciona.
