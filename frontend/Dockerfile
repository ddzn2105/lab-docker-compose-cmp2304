# Estágio 1: Build
FROM node:lts-alpine AS builder

# Define o diretório de trabalho dentro do container
WORKDIR /usr/src/app

# Copia os arquivos de manifesto de pacotes e instala as dependências
# Isso aproveita o cache de camadas do Docker, reinstalando dependências apenas se package*.json mudar.
COPY package*.json ./
RUN npm install

# Copia o restante do código-fonte da aplicação
COPY . .

# Expõe a porta que o Vite utiliza por padrão
EXPOSE 5173

# O comando para iniciar a aplicação em modo de desenvolvimento será fornecido pelo docker-compose.yml
# para garantir que o hot-reloading funcione corretamente.
# CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
