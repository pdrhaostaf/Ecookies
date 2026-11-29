# Configurar o painel administrativo (Supabase)

## Como funciona
- **Loja (`index.html`)**: lê o conteúdo publicado (produtos, textos, WhatsApp, preços) do banco Supabase, com leitura pública. O carrinho continua no `localStorage` de cada visitante.
- **Painel (`admin.html`)**: login com e-mail e senha (Supabase Auth). Só a conta administradora consegue gravar, e isso é imposto **no banco** (RLS), não no JavaScript.
- Enquanto o Supabase não estiver configurado (ou se estiver fora do ar), a loja usa `defaults.js` (os dados originais) ou a última versão vista no navegador.

## O que é público e o que é secreto
| Item | Onde fica | Público? |
|---|---|---|
| Project URL e chave `anon`/`publishable` | `config.js` | **Público (pode ir no GitHub)**: sozinha só permite o que as políticas liberam |
| Chave `service_role` / `secret` | — | **SECRETA: nunca coloque no site nem no GitHub** |
| Senha da administradora | só você (e o Supabase, com hash) | **Secreta**, nunca no código |

## Passo a passo
1. Crie uma conta em https://supabase.com → **New project** (anote a senha do banco, ela não vai para o site).
2. **Authentication → Users → Add user → Create new user**: e-mail e senha da administradora, marcando *Auto Confirm User*. Use uma senha longa e única.
3. **Authentication → Sign In / Providers** (ou *Settings*): **desative "Allow new users to sign up"**, para que ninguém crie contas.
4. Abra `supabase/setup.sql`, troque `TROQUE_PELO_EMAIL_DA_ADMIN@exemplo.com` pelo e-mail do passo 2 e cole tudo em **SQL Editor → New query → Run**. Isso cria a tabela, as políticas e o bucket de fotos `produtos`.
5. **Project Settings → API**: copie *Project URL* e a chave *anon* (ou *publishable*) para `config.js`. Não use a `service_role`.
6. **Authentication → URL Configuration**: em *Site URL* coloque o endereço do GitHub Pages (ex.: `https://seuusuario.github.io/ecookies/`).
7. Suba todos os arquivos para o GitHub (raiz do repositório): `index.html`, `admin.html`, `app.js`, `admin.js`, `content.js`, `defaults.js`, `config.js`, `cookie-art.js`, `styles.css`. A pasta `supabase/` e os `.md` são opcionais.
8. Abra `…/admin.html`, entre, vá em cada aba e clique **Salvar**. O primeiro salvamento grava os valores atuais no banco.

## Limitações e consequências
- `admin.html` é um endereço público, mas sem login ele não lê nem grava nada protegido. O botão "Gestão" e o `?admin` foram removidos de propósito.
- O número de WhatsApp agora vem do banco (aba *Início e WhatsApp*), não mais do `localStorage` nem de `STORE_WHATSAPP`.
- **Estoque** (abas *Produtos* e *Estoque*): campo vazio = ilimitado; `0` = a loja mostra "Esgotado" e bloqueia o pedido; qualquer número limita a quantidade por pedido (e avisa "Últimas N unidades" quando restam 5 ou menos). **O estoque não baixa sozinho**, pois os pedidos saem pelo WhatsApp: atualize na aba *Estoque* depois de vender. Dá para ajustar com os botões − e +.
- Produtos **indisponíveis (desmarcados em "Disponível") ou removidos** somem da loja e saem das sacolas dos clientes na próxima visita. Produtos esgotados continuam visíveis.
- **Categorias**: dá para editar ícone e textos das 3 originais (que não podem ser removidas) e criar/remover categorias novas; o menu superior é montado automaticamente. Uma categoria só pode ser removida depois que não tiver mais produtos.
- **Início e WhatsApp**: além do número, edita-se selo do topo, subtítulo da marca, título/frase da página inicial, avisos, chamadas e frase do rodapé.
- Mini cookies: edita-se preço do lote, nomes/destaque de massas e recheios e a galeria de fotos; os desenhos e a lista de massas/recheios são fixos.
- Ao trocar de aba com alterações não salvas, o painel pergunta antes de descartá-las.
- O conteúdo é limpo antes de aparecer: `< > " \`` são removidos dos textos.
- A sessão do painel fica guardada pelo Supabase no navegador (renovada automaticamente); use **Sair** em computadores compartilhados.
- Plano gratuito do Supabase pausa projetos sem uso por semanas; a loja continua com a última versão salva no navegador ou com `defaults.js`, mas vale acessar o painel de vez em quando.
