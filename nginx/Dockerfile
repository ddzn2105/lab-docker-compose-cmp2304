# Utiliza a imagem base do Nginx com Alpine Linux
FROM nginx:alpine

# Remove a configuração padrão do Nginx
RUN rm /etc/nginx/conf.d/default.conf

# Copia o arquivo de configuração customizado para o diretório de configurações do Nginx
COPY nginx.conf /etc/nginx/conf.d
