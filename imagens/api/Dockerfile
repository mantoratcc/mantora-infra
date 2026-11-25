# A imagem da API.
#
# O contexto é esta pasta (onde estão Mantora.sln, src/ e tests/):
#   docker build -t mantora/api:dev .
#
# A mesma imagem serve três papéis, e quem decide é o comando:
#   - a API            (padrão)
#   - o worker         (mesma entrada, com Workers__Habilitados=true)
#   - as migrações     (/app/efbundle)
# Três imagens para o mesmo código divergiriam na primeira correção aplicada só a uma delas.

# ---------------------------------------------------------------------------
# Compilação
# ---------------------------------------------------------------------------
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build

WORKDIR /src

# Os .csproj antes do código, numa camada só.
#
# Restaurar é o passo caro, e ele só depende das dependências declaradas. Copiando apenas os
# .csproj primeiro, trocar uma linha de C# reaproveita o restore inteiro; copiando tudo de uma
# vez, cada mudança de código baixaria os pacotes de novo.
COPY NuGet.config ./
COPY src/Mantora.Api/Mantora.Api.csproj                       src/Mantora.Api/
COPY src/Mantora.Application/Mantora.Application.csproj       src/Mantora.Application/
COPY src/Mantora.Domain/Mantora.Domain.csproj                 src/Mantora.Domain/
COPY src/Mantora.Infrastructure/Mantora.Infrastructure.csproj src/Mantora.Infrastructure/
COPY src/Mantora.Shared/Mantora.Shared.csproj                 src/Mantora.Shared/

# O projeto, e não a solução.
#
# `Mantora.Tests` tem como alvo o net10.0 enquanto todo o src/ é net9.0: restaurar a solução
# exigiria os dois SDKs aqui dentro para construir código que não vai para a imagem.
RUN dotnet restore src/Mantora.Api/Mantora.Api.csproj

COPY src/ src/

RUN dotnet publish src/Mantora.Api/Mantora.Api.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# ---------------------------------------------------------------------------
# As migrações, como um executável
# ---------------------------------------------------------------------------
# As migrações não são aplicadas no arranque da API — nunca foram, e não é descuido: subir
# duas réplicas que migram ao mesmo tempo é como se corrompe um esquema. Quem migra é um passo
# separado, que roda uma vez e termina.
#
# O `bundle` empacota as 60 migrações num executável que não precisa do SDK nem do dotnet-ef
# para rodar. É o que permite a imagem final ser a de runtime e ainda assim saber migrar.
FROM build AS migracoes

RUN dotnet tool install --global dotnet-ef --version 9.0.*
ENV PATH="/root/.dotnet/tools:${PATH}"

RUN dotnet ef migrations bundle \
    --project src/Mantora.Infrastructure \
    --startup-project src/Mantora.Api \
    --target-runtime linux-x64 \
    --self-contained \
    --output /app/efbundle \
    --force

# ---------------------------------------------------------------------------
# Execução
# ---------------------------------------------------------------------------
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final

# Debian, e não Alpine.
#
# Alpine pediria globalização invariante, e o produto formata data, hora e número em pt-BR: a
# economia de alguns megabytes sairia como "01/02" virando "02/01" na tela de quem usa.

WORKDIR /app

# curl entra só para o healthcheck.
#
# A imagem de runtime do .NET não traz cliente HTTP de linha de comando, e sem um deles o
# Compose e o Kubernetes não têm como perguntar "você está pronto?" de dentro do contêiner.
# Node resolveria isso com uma linha; aqui não há interpretador para chamar.
RUN apt-get update \
    && apt-get install --no-install-recommends -y curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build      /app/publish ./
COPY --from=migracoes  /app/efbundle ./efbundle

RUN chmod +x ./efbundle

# Porta 8080, e não 5093.
#
# 8080 é onde as imagens .NET escutam por convenção, e a porta de dentro do contêiner não
# precisa combinar com a de desenvolvimento — quem traduz é o proxy. Manter 5093 aqui
# significaria lembrar disso em todo manifesto.
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

# Sem root. O número vem das próprias imagens .NET, que já criam o usuário.
USER $APP_UID

ENTRYPOINT ["dotnet", "Mantora.Api.dll"]
