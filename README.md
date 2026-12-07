# Sistema Ascensão

App pessoal de treino gamificado (calistenia, hábitos, níveis e títulos). Funciona como web app instalável (PWA): abre em tela cheia pelo ícone da Tela de Início e funciona offline.

## Arquivos

- `index.html`: o app inteiro (HTML, CSS e JavaScript)
- `manifest.webmanifest`: nome, ícone e modo tela cheia
- `sw.js`: service worker que guarda o app para funcionar offline
- `icons/`: ícones da Tela de Início

## Publicar no GitHub Pages

1. Crie um repositório **público** chamado `sistema` (o Pages é grátis em repositório público).
2. Envie estes arquivos para a raiz do repositório, pelo site (Add file → Upload files) ou com `git push`.
3. Vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em um ou dois minutos o app estará em `https://SEU-USUARIO.github.io/sistema/`.

Nenhum dado seu vai para o repositório: o progresso fica salvo só no aparelho.

## Instalar no iPhone

1. Abra o endereço no **Safari**.
2. Toque em **Compartilhar → Adicionar à Tela de Início**.
3. Deixe **Abrir como App Web** ligado e toque em **Adicionar**.
4. Abra **pelo ícone** e faça o registro ou restaure o backup lá dentro. O app da Tela de Início tem um armazenamento separado da aba do Safari.

## Backup

- **Ajustes → Salvar backup em arquivo** gera um `.json`. No iPhone, salve no app Arquivos ou no iCloud Drive.
- **Ajustes → Restaurar backup** aceita o arquivo ou o texto copiado (inclusive o backup da versão que roda dentro do Claude).
- O app lembra você de fazer backup a cada 7 dias (+10 XP).

## Atualizar

Troque o `index.html` no repositório. O app busca a versão nova sempre que abre com internet.
Se mudar ícones ou o manifesto, aumente o número em `const CACHE = 'sistema-v1'` no `sw.js`.
