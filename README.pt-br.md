# AzerothCore Armory — Guia em Português

Este guia documenta a instalação, configuração e uso do AzerothCore Armory no macOS, incluindo os dois modos de fornecimento dos dados do visualizador 3D (Local e CDN), correções de acesso ao MySQL e configuração com múltiplos realms.

## Visão Geral
- O Armory é um site em Node/Express que lê dados dos bancos do seu servidor AzerothCore e exibe busca de personagens, páginas de personagem, guildas e arena.
- Renderiza um modelo 3D do personagem usando dados de `data/` locais ou via CDN.

## Pré‑requisitos
- Node.js e npm instalados
- Servidor AzerothCore rodando via Docker (compose oficial)
- Acesso ao MySQL do container `ac-database` (porta `3306` publicada para o host)

## Instalação
- Instale dependências:
```
npm install
```
- Construa:
```
npm run build
```

## Configuração (.env)
- Edite o arquivo `.env` na raiz do projeto, por exemplo:
```
ACORE_ARMORY_AOWOW_URL="https://wowgaming.altervista.org/aowow"
ACORE_ARMORY_WEBSITE_URL="http://localhost:48733"
ACORE_ARMORY_WEBSITE_NAME="Paradox Armory"
ACORE_ARMORY_WEBSITE_ROOT=""
ACORE_ARMORY_IFRAME_MODE__ENABLED=0
ACORE_ARMORY_IFRAME_MODE__URL="http://localhost:48733"
ACORE_ARMORY_LOAD_DBCS=1
ACORE_ARMORY_HIDE_GAME_MASTERS=0
ACORE_ARMORY_TRANSMOG_MODULE=0
ACORE_ARMORY_USE_ZAM_CDN=0

# Realm 1 (Muusland)
ACORE_ARMORY_REALMS__0__NAME="Muusland"
ACORE_ARMORY_REALMS__0__REALM_ID=1
ACORE_ARMORY_REALMS__0__AUTH_DATABASE="acore_auth"
ACORE_ARMORY_REALMS__0__CHARACTERS_DATABASE__HOST="localhost"
ACORE_ARMORY_REALMS__0__CHARACTERS_DATABASE__PORT=3306
ACORE_ARMORY_REALMS__0__CHARACTERS_DATABASE__USER="acore"
ACORE_ARMORY_REALMS__0__CHARACTERS_DATABASE__PASSWORD="acore"
ACORE_ARMORY_REALMS__0__CHARACTERS_DATABASE__DATABASE="acore_characters"

# Realm 2 (Paradox)
ACORE_ARMORY_REALMS__1__NAME="Paradox"
ACORE_ARMORY_REALMS__1__REALM_ID=1
ACORE_ARMORY_REALMS__1__AUTH_DATABASE="acore_auth"
ACORE_ARMORY_REALMS__1__CHARACTERS_DATABASE__HOST="localhost"
ACORE_ARMORY_REALMS__1__CHARACTERS_DATABASE__PORT=3306
ACORE_ARMORY_REALMS__1__CHARACTERS_DATABASE__USER="acore"
ACORE_ARMORY_REALMS__1__CHARACTERS_DATABASE__PASSWORD="acore"
ACORE_ARMORY_REALMS__1__CHARACTERS_DATABASE__DATABASE="acore_characters"

# World (compartilhado)
ACORE_ARMORY_WORLD_DATABASE__HOST="localhost"
ACORE_ARMORY_WORLD_DATABASE__PORT=3306
ACORE_ARMORY_WORLD_DATABASE__USER="acore"
ACORE_ARMORY_WORLD_DATABASE__PASSWORD="acore"
ACORE_ARMORY_WORLD_DATABASE__DATABASE="acore_world"

ACORE_ARMORY_DB_QUERY_TIMEOUT=10000
```
- `REALM_ID` deve corresponder ao `id` do `acore_auth.realmlist`.
- Para mostrar GMs, use `ACORE_ARMORY_HIDE_GAME_MASTERS=0`.

## Iniciar
```
npm start
```
- Acesse `http://localhost:48733/`.

## Corrigindo “Ajax error” na busca
- Se a tabela inicial exibir “Ajax error”, verifique os logs. O caso mais comum é erro de acesso ao MySQL:
  - “Access denied for user 'acore'@'172.20.0.1'” indica que o MySQL só permite `'acore'@'localhost'` e bloqueia conexões vindas da bridge do Docker.
- Solução: dar permissão ao usuário `acore` para qualquer host:
```
docker exec -i ac-database \
  mysql -uroot -p${DOCKER_DB_ROOT_PASSWORD:-password} \
  -e "CREATE USER IF NOT EXISTS 'acore'@'%' IDENTIFIED BY 'acore'; \
      GRANT SELECT ON acore_auth.* TO 'acore'@'%'; \
      GRANT SELECT ON acore_characters.* TO 'acore'@'%'; \
      GRANT SELECT ON acore_world.* TO 'acore'@'%'; \
      FLUSH PRIVILEGES;"
```
- Endpoint de busca: `src/armory/controllers/IndexController.ts:21–64`.
- Defaults robustos dos parâmetros do DataTables: `src/armory/DataTablesSsp.ts:69–91`.

## 3D Viewer — Dois modos

### Modo Local
- Defina `ACORE_ARMORY_USE_ZAM_CDN=0`.
- O servidor expõe estáticos das seguintes pastas (`src/armory/Armory.ts:136–143`):
  - `/data/meta` → `data/meta`
  - `/data/mo3` → `data/mo3`
  - `/data/textures` → `data/textures`
  - `/data/bone` → `data/bone`
  - `/data/background.png` → `data/modelviewer-background.png`
- Baixe os dados do model viewer:
```
npm run build
npm run fetchdata
```
- Alternativamente, baixe o pacote oficial e extraia:
```
curl -L -o /tmp/armory-data.tar.gz \
  https://github.com/r-o-b-o-t-o/azerothcore-armory/releases/download/v1.0.0/data.tar.gz
mkdir -p data
tar -xzf /tmp/armory-data.tar.gz -C data --strip-components=1
```
- Ajuste a estrutura (se os arquivos forem extraídos fora de `meta/`):
```
mkdir -p data/meta/character data/meta/charactercustomization2 \
        data/meta/item data/meta/npc data/meta/armor
mv -f data/character/* data/meta/character/
mv -f data/charactercustomization2/* data/meta/charactercustomization2/
mv -f data/item/* data/meta/item/ 2>/dev/null || true
mv -f data/npc/* data/meta/npc/ 2>/dev/null || true
mv -f data/armor/* data/meta/armor/ 2>/dev/null || true
```
- O viewer define `contentPath` e carrega o fundo local (`static/character.hbs:333–344, 409–413`).
- Dados de customização são lidos de `data/meta/charactercustomization2` (`src/armory/data/CharacterCustomization.ts:12–23`).

### Modo CDN (ZAM)
- Defina `ACORE_ARMORY_USE_ZAM_CDN=1`.
- O `contentPath` do viewer será `https://wow.zamimg.com/modelviewer/live/` (`src/armory/controllers/CharacterController.ts:218`).
- Valide a disponibilidade das URLs do CDN (alguns endpoints podem retornar 404). Se houver indisponibilidade do CDN, use o modo Local ou uma CDN própria.

### Usando uma CDN própria
Há duas abordagens:
1. Cache reverso da sua rota local `/data/*` em um CDN (Cloudflare/Akamai/Fastly). Mantenha `ACORE_ARMORY_USE_ZAM_CDN=0` e configure regras de cache para os caminhos `/data/meta`, `/data/mo3`, `/data/textures`, `/data/bone`.
2. Hospedar um bucket com a mesma hierarquia de arquivos e apontar o viewer para sua CDN. Para isso, altere o `contentPath` usado no template de personagem. Ex.: criar uma configuração `ACORE_ARMORY_CUSTOM_CDN_URL` e usar no código em `src/armory/controllers/CharacterController.ts:218` no lugar do domínio ZAM. Depois, suba todos os diretórios de `data/` para o seu bucket/CDN preservando caminhos.

## Multi‑realms
- Adicione blocos `ACORE_ARMORY_REALMS__N__...` para cada realm.
- `REALM_ID` deve bater com `acore_auth.realmlist.id`.
- O world DB é compartilhado entre todos os realms.

## Uso diário
- Página inicial: seleção de realm e busca server‑side (`static/index.hbs:10–21, 47–85`).
- Páginas de personagem e 3D: `static/character.hbs:21–34, 117–134, 179–195, 409–433`.
- Rotas principais: `src/armory/Armory.ts:145–165`.

## Solução de problemas
- Ajax error na tabela: verifique 500 em `/search`. Normalmente é acesso ao MySQL. Corrija permissões e credenciais no `.env`.
- “Access denied for user 'acore'@'172.20.0.1'”: aplique os GRANTs para `'acore'@'%'` (seção acima).
- 3D 404 para `data/meta/character/*.json`: reestruture os diretórios para `data/meta/*` e reabra a página.
- 3D não habilita: limpe o cookie `disable-3d-viewer` ou marque a opção “Enable 3D viewer” na página.

### 3D — Assets locais retornando 404
- Sintoma: no console do navegador aparecem muitos `404` para caminhos como `/data/textures/<id>.png`, `/data/mo3/<id>.mo3` ou `/data/bone/<id>.bone`.
- Causa: arquivos extraídos ficaram soltos na raiz `data/` em vez dos diretórios servidos pelo Express.
- Correção rápida:
  - `mkdir -p data/textures data/mo3 data/bone`
  - `find data -maxdepth 1 -type f -name '*.png'  -exec mv -f {} data/textures/ \;`
  - `find data -maxdepth 1 -type f -name '*.mo3'  -exec mv -f {} data/mo3/ \;`
  - `find data -maxdepth 1 -type f -name '*.bone' -exec mv -f {} data/bone/ \;`
- Estrutura esperada pelo servidor (`src/armory/Armory.ts:175`):
  - `/data/meta` → `data/meta/*`
  - `/data/mo3` → `data/mo3/*`
  - `/data/textures` → `data/textures/*`
  - `/data/bone` → `data/bone/*`

### 3D — Falta de meta ou nomes divergentes (scourge ↔ undead)
- Sintoma: `AJAX /data/meta/character/scourgefemale.json 404 Not Found`.
- Causa: alguns pacotes usam `undeadfemale.json`/`undeadmale.json` no lugar de `scourge*`.
- Soluções:
  - Criar aliases locais:
    - `cp data/meta/character/undeadfemale.json data/meta/character/scourgefemale.json`
    - `cp data/meta/character/undeadmale.json   data/meta/character/scourgemale.json`
  - O servidor já possui fallback CDN para esse caso (`src/armory/Armory.ts:149`). Se o arquivo não existir localmente, ele tenta baixar a variante `undead*` e salva localmente.

### 3D — Diretórios `data/armor/*` não migrados
- Sintoma: erros ao mover `data/armor/*` para `data/meta/armor/*` com `mv: Directory not empty`.
- Causa: há conteúdo prévio em `data/meta/armor/*`.
- Correção segura: mesclar conteúdos sem sobrescrever diretórios existentes.
  - `rsync -a data/armor/ data/meta/armor/`

### Ferramenta de dados — Erro de tipos no inflate
- Sintoma (TypeScript): `Argument of type 'Buffer' is not assignable to parameter of type 'Data'` ao inflar modelos MO3.
- Causa: `pako.inflate` espera `Uint8Array | ArrayBuffer | string`, mas foi passado `Buffer`.
- Correção no código (`src/tools/fetchdata.ts:393`):
  - `const inflated = pako.inflate(new Uint8Array(compressedData));`
  - `const data = Buffer.from(inflated);`
- Após corrigir, reconstruir e reexecutar:
  - `npm run build`
  - `npm run fetchdata`

### Checklist de verificação rápida
- Conferir presença de meta por raça/gênero:
  - `node -e "const fs=require('fs');const races=['human','nightelf','dwarf','gnome','draenei','orc','troll','tauren','bloodelf','scourge'];const g=['male','female'];let m=[];for(const r of races){for(const x of g){const p=\`data/meta/character/${r}${x}.json\`;if(!fs.existsSync(p))m.push(p);}}console.log('Missing:',m.length);console.log(m.join('\\n'));"`
- Testar um asset local qualquer:
  - `curl -s -o /dev/null -w "%{http_code}\n" http://localhost:48733/data/meta/character/trollmale.json`
- Acessar uma página e inspecionar o carregamento:
  - `http://localhost:48733/character/Muusland/Ezbek`

## Comandos de verificação
- Testar `/search` via terminal:
```
curl -s "http://localhost:48733/search?draw=1&start=0&length=10&realm=Muusland"
```
- Conferir um asset do personagem local:
```
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:48733/data/meta/character/trollfemale.json
```
- Conferir realm no banco:
```
SELECT id, name FROM acore_auth.realmlist;
```

## Referências de código
- Estáticos `data/` servidos: `src/armory/Armory.ts:136–143`
- Conteúdo do viewer e CDN: `src/armory/controllers/CharacterController.ts:218`, `static/character.hbs:409–413`
- Busca `/search`: `src/armory/controllers/IndexController.ts:21–64`
- Defaults do DataTables: `src/armory/DataTablesSsp.ts:69–91`
- Customização de personagem: `src/armory/data/CharacterCustomization.ts:12–23`
