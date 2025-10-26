# Etapa 1: Build de dependências
FROM node:20-alpine AS build

WORKDIR /app

# Copia só os manifests primeiro pra aproveitar cache
COPY package*.json yarn.lock* ./

# Instala dependências conforme o lockfile disponível
RUN if [ -f yarn.lock ]; then \
      yarn install --frozen-lockfile; \
    elif [ -f package-lock.json ]; then \
      npm ci; \
    else \
      npm install; \
    fi

# Copia o restante do projeto (não só src)
COPY . .

# Define ambiente
ENV NODE_ENV=production

# Exclui dependências de dev e arquivos desnecessários
RUN if [ -f yarn.lock ]; then \
      yarn install --production --ignore-scripts --prefer-offline; \
    else \
      npm prune --production; \
    fi

# Etapa 2: Runtime mais leve
FROM node:20-alpine

WORKDIR /app

# Copia apenas o necessário do build
COPY --from=build /app ./

# Usa usuário não-root
USER node

# Expõe porta
EXPOSE 3001

# Usa o script de start configurado no package.json
CMD ["npm", "start"]
