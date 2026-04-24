# Minha Rotina

App pessoal de rotina diária. Fiz pra mim mesmo porque nunca me adaptei aos
apps de to-do que testei — ou tinham features demais, ou travavam com plano
pago, ou não tinham o que eu queria.

🔗 **[Acessar o app](https://aminharotina.netlify.app)**

## O que faz

- Lista de tarefas do dia separadas por período (manhã, tarde, noite)
- Rotina fixa: tarefas que se repetem todo dia aparecem sozinhas
- Registra a hora exata em que cada tarefa foi concluída
- Streak de dias seguidos cumprindo 100% da rotina
- Histórico dos últimos 14 dias com porcentagem de conclusão
- Notas em cada tarefa pra detalhes e lembretes
- Prioridade, categorias (trabalho, estudo, saúde, pessoal, casa)
- Export/import dos dados em JSON pra backup

## Stack

HTML, CSS e JavaScript puro. Sem framework, sem build, sem dependência.
Um arquivo `index.html` com tudo dentro.

Os dados ficam no `localStorage` do navegador — nada vai pra servidor
nenhum, é 100% local e privado.

## PWA

Funciona como app instalável no celular (Android e iOS) com service worker
pra usar offline. Depois de aberto uma vez, não precisa mais de internet.

## Como instalar no celular

**Android (Chrome):** abre o link → menu ⋮ → "Instalar app"

**iPhone (Safari):** abre o link → botão compartilhar → "Adicionar à Tela de Início"
