**1. Criar o diretório do Navidrome**
sudo mkdir -p /srv/navidrome/data


O diretório ´data´ armazenará o banco de dados e as configurações do Navidrome.

**2. Ajustar as permissões**
A documentação recomenda que o usuário do container seja proprietário da pasta de dados e tenha permissão de leitura sobre as músicas.
sudo chown -R 1000:1000 /srv/navidrome/data


Não precisamos alterar as permissões da pasta de músicas agora, pois ela já está sendo utilizada pelo Ampache.

**3. Entrar no diretório**
cd /srv/navidrome


**4. Criar o Docker Compose**
sudo nano docker-compose.yml


Insira:

services:
  navidrome:
    image: navidrome/navidrome:latest
    container_name: navidrome
    user: "1000:1000"
    ports:
      - "4533:4533"
    restart: unless-stopped
    environment:
      ND_LOGLEVEL: info
    volumes:
      - "/srv/navidrome/data:/data"
      - "/media/mp3:/music:ro"


Salve com Ctrl + O, Enter e saia com Ctrl + X.

**5. Validar a configuração**
sudo docker compose config


Se não apresentar erros, podemos continuar.

**6. Baixar a imagem**
sudo docker compose pull


**7. Iniciar o Navidrome**
sudo docker compose up -d


**8. Verificar o container**
sudo docker ps


Verifique também os logs:
sudo docker logs navidrome


**9. Acessar o Navidrome**
Abra no navegador:

Navidrome
Porta 4533

http://IP-DO-HOMELAB:4533

Na primeira abertura, crie o seu usuário administrador e a senha.
