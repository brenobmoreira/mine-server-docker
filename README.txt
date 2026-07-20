# Servidores de Minecraft - Docker

Este repositório contém dois servidores independentes, cada um na sua pasta
dentro de `docker/`, cada um com seu próprio `docker-compose.yml`, `.env` e
pasta de dados em `data/`:

* `docker/vanilla` — servidor PaperMC (vanilla + plugins), porta 25565.
* `docker/mods`    — servidor com o modpack "Dungeon Heroes" (Fabric) via
  CurseForge (AUTO_CURSEFORGE), porta 25566.

Os dois podem rodar ao mesmo tempo na mesma máquina, sem conflito de porta
ou de nome de container.

## 0. Pré-requisitos únicos do servidor com mods

1. Gerar sua própria API Key do CurseForge em https://console.curseforge.com/
   (seção "API Keys") e colar em `docker/mods/.env`, na variável
   `CF_API_KEY`.
2. `docker/mods/.env` já está preenchido com a mesma PLAYIT_SECRET_KEY do
   servidor vanilla — isso funciona para os dois túneis se o playit.gg
   permitir múltiplos tunnels na mesma secret key. Se notar conflito
   (um túnel derrubando o outro), crie um segundo tunnel dedicado no painel
   do playit.gg e troque a chave em `docker/mods/.env`.

## 1. Ligar o Túnel (Playit.gg)

Cada pasta sobe seu próprio túnel junto com `docker compose up -d`
(serviço `playit`). Verifique o IP gerado na aba "Tunnels" no painel do
site playit.gg.

## 2. Ligar um Servidor de Minecraft

* Servidor vanilla (Paper):
  cd ~/minecraft-server/docker/vanilla
  sudo docker compose up -d

* Servidor com mods (Dungeon Heroes):
  cd ~/minecraft-server/docker/mods
  sudo docker compose up -d
  Na primeira subida ele baixa o modpack inteiro (mods + loader Fabric),
  acompanhe com:
  sudo docker compose logs -f minecraft

## 3. Gerenciar Jogadores (Whitelist e Admin)

* Vanilla:
  sudo docker exec -i mc_server rcon-cli whitelist add <NICK_DO_JOGADOR>
  sudo docker exec -i mc_server rcon-cli op <SEU_NICK>

* Mods:
  sudo docker exec -i mc_server_mods rcon-cli whitelist add <NICK_DO_JOGADOR>
  sudo docker exec -i mc_server_mods rcon-cli op <SEU_NICK>

## 4. Como Conectar no Jogo

* Vanilla: `localhost:25565` (local) ou o endereço gerado no túnel Playit
  do servidor vanilla (externos).
* Mods: `localhost:25566` (local) ou o endereço gerado no túnel Playit do
  servidor de mods (externos). Os jogadores precisam ter o mesmo modpack
  Fabric instalado no client (o CurseForge/Overwolf App instala
  automaticamente).

## 5. Como Desligar um Servidor

Dentro da pasta do servidor desejado (`docker/vanilla` ou `docker/mods`):
  sudo docker compose stop

## 6. Atualizando o modpack de mods

Dentro de `docker/mods`:
  sudo docker compose up -d
A imagem detecta uma nova versão do CF_SLUG e atualiza automaticamente,
preservando o mundo salvo em `data/mods`.
