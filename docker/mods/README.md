# Servidor com Mods — Modpack "Dungeon Heroes" (Fabric)

Servidor de Minecraft rodando o modpack
[Dungeon Heroes](https://www.curseforge.com/minecraft/modpacks/dungeon-heroes)
via CurseForge, usando o recurso `AUTO_CURSEFORGE` da imagem
`itzg/minecraft-server`. Ele baixa e mantém atualizado o modpack inteiro
(loader Fabric + mods + versão do Minecraft certa) automaticamente.

Roda em paralelo com o servidor vanilla (`docker/vanilla`), em porta e
containers diferentes — não precisa desligar um pra ligar o outro.

## O que precisa ser feito antes do primeiro `up`

1. **API Key do CurseForge** (`CF_API_KEY` no `.env` desta pasta)
   - Crie uma conta/faça login em https://console.curseforge.com/
   - Vá em "API Keys" e gere uma chave nova.
   - Cole o valor em `docker/mods/.env`, na variável `CF_API_KEY`.
   - Serve pra autenticar as requisições de download do modpack — a
     CurseForge exige isso de qualquer app de terceiros desde 2021. Sem uma
     chave própria, o servidor usa a chave padrão embutida na imagem, que é
     compartilhada por todo mundo que usa `itzg/minecraft-server` e pode
     esbarrar em limite de requisições.

2. **Secret Key do Playit.gg** (`PLAYIT_SECRET_KEY` no `.env` desta pasta)
   - Hoje está com a mesma chave do servidor vanilla, só pra já funcionar.
   - Se os dois túneis brigarem entre si (um derrubar o outro), crie um
     **segundo tunnel** dedicado no painel do playit.gg e troque a chave
     aqui.

3. **Memória disponível na máquina**: o serviço está configurado com
   `MEMORY: 6G` — modpacks consomem bem mais RAM que um servidor vanilla.
   Confirme que a máquina tem memória sobrando pra isso além do que o
   servidor vanilla já usa (4G).

## Como trocar de modpack ou de mods avulsos

- **Outro modpack pronto do CurseForge**: troque `CF_SLUG` no
  `docker-compose.yml` pelo slug do novo pack (é o final da URL, ex:
  `curseforge.com/minecraft/modpacks/<slug>`).
- **Montar sua própria lista de mods** (em vez de um modpack pronto): troque
  `TYPE` para `FABRIC` (ou `FORGE`/`NEOFORGE`, dependendo do loader dos mods
  escolhidos), remova `CF_SLUG` e use a variável `CURSEFORGE_FILES` listando
  os mods (por slug, URL ou id) escolhidos em
  curseforge.com/minecraft/mc-mods — filtrando por versão do Minecraft e
  loader compatíveis entre si.

## Subir o servidor

```
cd ~/minecraft-server/docker/mods
sudo docker compose up -d
```

Na primeira subida ele baixa o modpack inteiro — pode demorar vários
minutos dependendo do tamanho. Acompanhe com:

```
sudo docker compose logs -f minecraft
```

## Gerenciar jogadores

```
sudo docker exec -i mc_server_mods rcon-cli whitelist add <NICK_DO_JOGADOR>
sudo docker exec -i mc_server_mods rcon-cli op <SEU_NICK>
```

## Conectar no jogo

- Local: `localhost:25566`
- Externo: endereço gerado no túnel Playit deste servidor (aba "Tunnels" no
  painel do playit.gg).
- O jogador precisa ter o **mesmo modpack** instalado no client, com Fabric
  na mesma versão. O app da CurseForge/Overwolf instala o pack completo
  automaticamente a partir do link do modpack.

## Atualizar o modpack

Quando sair uma versão nova do Dungeon Heroes:

```
cd ~/minecraft-server/docker/mods
sudo docker compose up -d
```

A imagem detecta a nova versão do `CF_SLUG` e atualiza sozinha, preservando
o mundo salvo em `data/mods`.

## Desligar

```
cd ~/minecraft-server/docker/mods
sudo docker compose stop
```
