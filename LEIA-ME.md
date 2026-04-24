# Minha Rotina — guia de instalação

## O que é isso
Um app web (PWA) completo da sua rotina diária. Funciona offline, salva tudo no próprio celular, vira ícone na tela inicial.

## Arquivos da pasta
- `index.html` — o app inteiro
- `manifest.json` — diz ao navegador que é um app instalável
- `service-worker.js` — faz funcionar offline
- `icon-192.png` / `icon-512.png` — ícones do app
- `LEIA-ME.md` — este guia

---

## Passo 1 — Subir no Netlify (2 minutos)

1. Entre em **https://app.netlify.com** (já está logado)
2. Clique em **"Add new site"** → **"Deploy manually"** (ou procure a área "Sites" e arraste)
3. **Arraste a pasta inteira** `minha-rotina` (não o ZIP — a pasta descompactada) pra aquela área grande que diz "Drag and drop your site output folder here"
4. Aguarde alguns segundos. O Netlify vai te dar um link tipo `https://algum-nome-aleatorio-12345.netlify.app`

Pronto, seu app tá no ar.

### Opcional — nome bonito
Na página do seu site, clica em **"Site configuration"** → **"Change site name"** e escolhe algo como `minha-rotina-joao`. O link vira `https://minha-rotina-joao.netlify.app`.

---

## Passo 2 — Instalar no celular (1 minuto)

Abre o link do Netlify no celular.

### No Android (Chrome)
- Vai aparecer um banner embaixo: **"Instale o app na sua tela inicial"** → toca em "Instalar"
- Se não aparecer: menu ⋮ do Chrome → **"Instalar app"** ou **"Adicionar à tela inicial"**

### No iPhone (Safari)
- Toca no botão de **compartilhar** (quadradinho com seta pra cima)
- Rola pra baixo → **"Adicionar à Tela de Início"**
- Toca em "Adicionar" no canto superior direito

Pronto. Abre como app de verdade, sem barra do navegador, com seu ícone na tela inicial.

---

## Como funciona

- **Dados salvos no próprio celular** — nada vai pra nenhum servidor. É 100% privado.
- **Funciona offline** — depois de abrir uma vez, funciona sem internet.
- **Atualizações** — se você trocar o arquivo no Netlify no futuro, o app atualiza sozinho na próxima vez que abrir com internet.

## Backup

No menu do app (três pontinhos no canto), tem **"Exportar dados (JSON)"**. Faz isso de vez em quando pra guardar um backup. Se trocar de celular, no outro aparelho você usa **"Importar dados (JSON)"** pra recuperar tudo.

## Usar em mais de um aparelho

Os dados ficam em cada aparelho separadamente (celular e computador não sincronizam). Pra migrar, exporta no antigo e importa no novo.

---

## Problemas comuns

**"Não aparece opção de instalar"**
- No iPhone só funciona pelo **Safari**, não pelo Chrome.
- No Android tem que ser Chrome, Edge ou Samsung Internet.

**"Perdi meus dados"**
- Limpar cache do navegador apaga os dados. Por isso exporta backup de vez em quando.
- No app instalado (na tela inicial), os dados sobrevivem a fechamento normal.

**"Posso editar o app?"**
- Sim, tudo é HTML/CSS/JS puro no `index.html`. Abre em qualquer editor de texto.
