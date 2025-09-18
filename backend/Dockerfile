# Estágio 1: Build
FROM node:lts-alpine AS builder

# Define o diretório de trabalho
WORKDIR /usr/src/app

# Copia os arquivos de definição de pacotes e instala as dependências
COPY package*.json ./
RUN npm install

# Copia o restante dos arquivos do projeto
COPY . .

# Expõe a porta padrão do NestJS
EXPOSE 3000

# O comando para iniciar a aplicação será passado pelo docker-compose.yml
# para permitir o modo de desenvolvimento com hot-reloading.
# CMD ["npm", "run", "start:dev"]
