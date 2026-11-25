# A imagem do frontend.
#
# Contexto é esta pasta:
#   docker build -t mantora/web:dev .

# ---------------------------------------------------------------------------
# Dependências
# ---------------------------------------------------------------------------
# Debian slim, e não Alpine.
#
# O Tailwind v4 compila CSS com o lightningcss, que é binário nativo, e o mesmo vale por
# tabela para outras dependências. Alpine usa musl em vez de glibc, e cada uma dessas peças
# precisa publicar uma variante própria — quando uma não publica, o erro aparece no build do
# CSS, longe da causa. Os megabytes a mais compram previsibilidade.
FROM node:22-bookworm-slim AS deps

WORKDIR /app

# `npm ci` e não `npm install`: instala exatamente o que está no package-lock.json. O install
# pode resolver versão nova e fazer a imagem de hoje diferir da de ontem sem ninguém pedir.
COPY package.json package-lock.json ./
RUN npm ci

# ---------------------------------------------------------------------------
# Compilação
# ---------------------------------------------------------------------------
FROM node:22-bookworm-slim AS build

WORKDIR /app

# O endereço da API é decidido aqui, e não na execução.
#
# `NEXT_PUBLIC_API_URL` é lida pelo navegador, então o bundler a escreve dentro do JavaScript
# durante o build: não existe como trocá-la depois sem reconstruir. O valor padrão é um caminho
# relativo de propósito — assim o navegador pede à mesma origem que serviu a página, e quem
# encaminha para a API é o proxy (Caddy no Compose, Ingress no cluster).
#
# É isso que faz uma imagem só servir localhost, rede local e cluster. Um host fixo aqui
# exigiria uma imagem por ambiente.
ARG NEXT_PUBLIC_API_URL=/api/v1
ENV NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}

ENV NEXT_TELEMETRY_DISABLED=1

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# O build precisa de rede: src/app/layout.tsx importa de `next/font/google`, e as fontes são
# baixadas e embutidas agora. Sem saída para a internet, é aqui que o build para.
RUN npm run build

# ---------------------------------------------------------------------------
# Execução
# ---------------------------------------------------------------------------
FROM node:22-bookworm-slim AS final

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# 0.0.0.0, e não localhost: escutar só a interface de loopback deixaria o servidor inalcançável
# de fora do contêiner, que é o único lugar de onde alguém vai chamar.
ENV HOSTNAME=0.0.0.0
ENV PORT=3000

# Os três pedaços do `output: "standalone"`.
#
# O `server.js` e o node_modules mínimo vêm em `.next/standalone`. `.next/static` e `public`
# ficam de fora dele de propósito — a ideia do Next é que uma CDN os sirva — e precisam ser
# copiados à mão, senão a aplicação sobe sem CSS e sem imagem.
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public

# O usuário `node` já existe na imagem oficial.
USER node

EXPOSE 3000

CMD ["node", "server.js"]
