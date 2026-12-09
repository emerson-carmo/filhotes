# Cadastro de Filhotes — como usar e publicar

Arquivos:
- `index.html` — a aplicação inteira (uma página só, **não contém dados**).
- `base_inicial.json` — a sua base atual (8 temporadas, 16 matrizes, listas de nomes). **Privado: nunca publique este arquivo.**

---

## Modo recomendado — usar a pasta do OneDrive no computador (sem publicar nada)

1. Deixe os arquivos numa pasta **dentro do OneDrive do seu Windows** (a pasta precisa estar sincronizada).
2. Abra o `index.html` com dois cliques, **no Google Chrome ou no Microsoft Edge**. Se abrir em outro navegador, use "Abrir com" e escolha um deles.
3. Clique em **Escolher a pasta…** e selecione a pasta onde estão os arquivos. Escolha a própria pasta dos arquivos, e não "Documentos" ou "Downloads" (o navegador bloqueia essas). Se a pasta estiver dentro de uma pasta bloqueada, crie uma subpasta e use-a.
4. Autorize o acesso. Como ainda não há base salva, o aplicativo encontra o `base_inicial.json` e pergunta se quer importá-lo: responda OK.
5. Pronto. A base passa a ser o arquivo `filhotes.json` nessa pasta, com uma cópia por dia na subpasta `backups`. O OneDrive sincroniza sozinho com a nuvem.

Nos próximos acessos, abra o `index.html` e clique em **Continuar com a pasta…** (o navegador pede para confirmar a permissão). Dica: crie um atalho do `index.html` na área de trabalho.

Limites: funciona no computador (Chrome/Edge). Não funciona no celular. Se o mesmo `filhotes.json` for alterado em dois computadores ao mesmo tempo, o aplicativo avisa do conflito.

---

## Opção A — só testar, sem salvar na pasta (2 minutos)

1. Dê dois cliques em `index.html` (abre no navegador).
2. Clique em **Carregar base_inicial.json** e escolha o arquivo.
3. Navegue pelas abas: Painel, Filhotes, Matrizes, Nomes, Verificações, Dados.

No modo teste os dados ficam só naquele navegador. Serve para conhecer e aprovar as telas.

---

## Opção B — Entrar com a conta Microsoft (de qualquer aparelho; mais trabalhoso)

O login com a Microsoft exige que a página esteja num endereço `https://`. São três etapas.

### Etapa A — Publicar a página (grátis)

Opção GitHub Pages:
1. Crie uma conta em github.com e um repositório **público** chamado `filhotes`.
2. Envie **somente o `index.html`** (Add file → Upload files). Não envie o `base_inicial.json`.
3. Em Settings → Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)` e salve.
4. Em alguns minutos a página abre em `https://SEU-USUARIO.github.io/filhotes/`. Anote esse endereço (com a barra no final).

É seguro o repositório ser público: o `index.html` não tem nenhum dado seu. Quem abrir o endereço só vê a tela de login e não consegue acessar o seu OneDrive.

### Etapa B — Registrar o aplicativo na Microsoft (grátis)

1. Acesse https://entra.microsoft.com (ou https://portal.azure.com) com a sua conta Hotmail/Outlook. Se pedirem para criar uma conta Azure gratuita, aceite: registrar um aplicativo não tem custo.
2. Vá em **Identidade › Aplicativos › Registros de aplicativo › Novo registro**.
3. Nome: `Cadastro de Filhotes`.
4. Tipos de conta com suporte: **Somente contas pessoais da Microsoft**.
5. URI de redirecionamento: plataforma **Aplicativo de página única (SPA)** e o endereço da Etapa A (ex.: `https://SEU-USUARIO.github.io/filhotes/`).
6. Clique em Registrar e copie o **ID do aplicativo (cliente)**.
7. Em **Permissões de API › Adicionar uma permissão › Microsoft Graph › Permissões delegadas**, marque **Files.ReadWrite.AppFolder** e salve.

### Etapa C — Primeiro acesso

1. Abra o endereço da Etapa A.
2. Cole o ID do aplicativo e clique em **Entrar com a Microsoft**. Aceite a permissão quando pedir.
3. Como ainda não há base no OneDrive, o aplicativo pergunta se quer importar: escolha o `base_inicial.json`.
4. Pronto. A base fica em **OneDrive › Aplicativos › Cadastro de Filhotes › `filhotes.json`**. Uma cópia diária é guardada na subpasta `backups`.

Nos acessos seguintes basta abrir o endereço e entrar. Dica: salve o endereço nos favoritos.

---

## Segurança

- A permissão é restrita à **pasta do próprio aplicativo**: ele não enxerga o resto do seu OneDrive.
- O ID do aplicativo não é segredo.
- Ninguém vê seus dados sem entrar na sua conta Microsoft.

## Uso no dia a dia

- Tudo é salvo automaticamente (o selo no canto superior direito mostra "Salvo às …").
- Em **Nomes**, o botão ✎ padroniza um nome em todos os registros de uma vez.
- Em **Dados** você baixa a planilha Excel (.xlsx) e uma cópia da base (.json).
- Se editar em dois lugares ao mesmo tempo, o aplicativo avisa do conflito e baixa uma cópia das suas alterações antes de recarregar.
- A partir do momento em que passar a usar a aplicação, ela é a base principal. Alterações feitas depois na planilha `.xlsm` não voltam para ela.

## Opção C – Google Drive (sem instalar nada)

1. Google Cloud Console: criar projeto, ativar a **Google Drive API**.
2. Google Auth Platform: público **Externo**, escopo `.../auth/drive.file`, publicar o app (Em produção).
3. Clientes › Criar cliente › **Aplicativo da Web**; origem JavaScript autorizada: `https://emerson-carmo.github.io` (sem barra no final).
4. Colar o **ID do cliente** na tela inicial do app › "Entrar com o Google". Na primeira vez, importar o `filhotes.json` mais recente.
5. A base fica em Google Drive › **Cadastro de Filhotes** › `filhotes.json`; cópia diária em `backups`.
6. Para o ID já vir preenchido em qualquer aparelho, colar o ID na constante `GOOGLE_CLIENT_ID_PADRAO` do `index.html` e republicar.
