# Servidor de Minecraft - PaperMC + Playit.gg

Este repositório contém os passos para iniciar e gerenciar o servidor de Minecraft utilizando Docker e Playit.gg para contornar o CGNAT.

## 1. Ligar o Túnel (Playit.gg)
O túnel é responsável por gerar o IP público para os jogadores externos se conectarem.
* Abra um terminal.
* Execute o comando do agente (substitua `<SUA_SECRET_KEY>` pela chave obtida no painel do playit.gg):
  sudo docker run --rm -it --net=host -e SECRET_KEY=<SUA_SECRET_KEY> ghcr.io/playit-cloud/playit-agent:1.0
* Nunca commite a secret_key no repositório — mantenha-a apenas local (ex: variável de ambiente ou arquivo `.env` ignorado pelo git).
* Mantenha este terminal aberto (se fechar, o túnel cai).
* Verifique o IP gerado na aba "Tunnels" no painel do site playit.gg.

## 2. Ligar o Servidor de Minecraft
O servidor roda em um container Docker isolado em segundo plano.
* Abra um NOVO terminal.
* Navegue até a pasta do servidor: 
  cd ~/minecraft-server
* Suba o servidor: 
  sudo docker compose up -d

## 3. Gerenciar Jogadores (Whitelist e Admin)
Como o servidor é trancado por padrão, é necessário liberar os nicks manualmente pelo terminal.
* Adicionar alguém à whitelist: 
  sudo docker exec -i mc_server rcon-cli whitelist add <NICK_DO_JOGADOR>
* Dar permissão de administrador (OP): 
  sudo docker exec -i mc_server rcon-cli op <SEU_NICK>

## 4. Como Conectar no Jogo
* Host (Máquina Local): Conectar pelo endereço `localhost`
* Amigos (Externos): Conectar pelo endereço gerado no Playit (ex: palavra-aleatoria.auto.playit.gg).

## 5. Como Desligar o Servidor
Para garantir que o mapa seja salvo corretamente e liberar a memória da máquina:
* Volte ao terminal do Playit e pressione `Ctrl + C` para derrubar o túnel.
* No terminal do servidor, execute: 
  sudo docker compose stop
