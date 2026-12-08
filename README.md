🎀 Meu organizador

Organizador pessoal com calendário, eventos, contas e bloco de notas com listas, feito para o dia a dia e para a faculdade. Tem visual em roxo neon sobre fundo escuro e pode ser instalado como aplicativo no celular e no computador.

🔗 Acesse: https://SEU-USUARIO.github.io/organizador/

Troque SEU-USUARIO pelo seu nome de usuário do GitHub.

✨ Funcionalidades
Calendário: visão mensal com marcações nos dias que têm eventos ou contas. Ao tocar em um dia, aparece tudo o que está marcado nele.
Eventos: cadastro com título, data, horário e detalhes, com lista dos próximos e dos passados.
Contas: nome, valor e vencimento, com opção de repetir todo mês. Dá para marcar como paga e ver o total do mês e quanto ainda falta pagar.
Notas: bloco de notas com título, lista de itens que podem ser marcados e um campo de texto livre. Funciona separado do calendário.
Instalável (PWA): pode ser adicionado à tela inicial do celular ou à área de trabalho, com ícone próprio e em tela cheia.
Dados no próprio aparelho: tudo é salvo no navegador, sem login e sem servidor.
📱 Como instalar

Android (Chrome): abra o link, toque nos três pontinhos e escolha Instalar app.

iPhone (Safari): abra o link no Safari, toque no botão de compartilhar e escolha Adicionar à Tela de Início.

Computador (Chrome ou Edge): abra o link e clique no ícone de instalar na barra de endereço.

💻 Como usar no computador, sem internet
Baixe ou clone este repositório.
Dê dois cliques no index.html para abrir no navegador.
(Windows) Para criar um atalho com ícone na área de trabalho, rode o criar-atalho.bat. Os arquivos .bat e icone.ico são opcionais e servem só para isso.
🗂️ Estrutura
├── index.html          # estrutura da página
├── style.css           # visual (cores, layout, tema roxo neon)
├── script.js           # lógica: calendário, eventos, contas, notas e salvamento
├── fundo.jpg           # imagem de fundo
├── manifest.json       # informações para instalar como app
├── sw.js               # service worker (cache para abrir sem internet)
├── icon-192.png        # ícone do app
├── icon-512.png        # ícone do app
├── abrir-organizador.bat   # (Windows) abre o sistema com dois cliques
├── criar-atalho.bat        # (Windows) cria o atalho na área de trabalho
└── icone.ico               # ícone usado pelo atalho do Windows
🛠️ Tecnologias
HTML5, CSS3 e JavaScript puro, sem frameworks e sem dependências
localStorage para guardar os dados no navegador
PWA com manifest.json e service worker
Hospedagem gratuita no GitHub Pages
⚠️ Limitações
Os dados ficam só no aparelho e no navegador em que foram criados. Celular e computador não sincronizam.
Desinstalar o app ou limpar os dados do navegador apaga as anotações.
Ainda não dá para editar um item já criado: é preciso excluir e criar de novo.
🚀 Ideias para o futuro
[ ] Editar eventos, contas e itens
[ ] Backup: exportar e importar os dados em um arquivo
[ ] Sincronizar entre celular e computador
[ ] Categorias e etiquetas nas notas
[ ] Lembretes de vencimento
👩‍💻 Autora

Feita por Laura Minuti dos Anjos, estudante de Ciência da Computação.
