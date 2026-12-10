# OPEE — site da Organização de Preservação de Espaços Verdes Escolares

Site estático em português (Portugal), com a logo enviada, apresentação do projeto, registo, início de sessão, reposição de palavra-passe e área de membro. A área de membro e o saldo são demonstrativos para o trabalho escolar; o site não reconhece latas nem movimenta dinheiro.

## Ativar cadastro e login reais

O site usa o Supabase Auth. Sem credenciais, os formulários ficam bloqueados e explicam o que falta configurar. Para ativar:

1. Cria um projeto no Supabase e abre **Authentication → Providers → Email**.
2. Copia a **Project URL** e a **publishable/anon key** das definições da API do projeto.
3. Em `app.js`, preenche `supabaseUrl` e `supabaseAnonKey` no objeto `OPEE_CONFIG`.
4. Em **Authentication → URL Configuration**, acrescenta o endereço publicado em **Site URL** e **Redirect URLs** (e o endereço local usado para desenvolvimento).
5. Publica os ficheiros. O Supabase pode exigir confirmação do email antes do primeiro acesso, conforme as definições do projeto.

A chave pública anon/publishable foi concebida para estar no frontend, mas configura as regras de segurança (RLS) antes de adicionares dados pessoais. **Nunca** coloques uma `service_role`/secret key no site.

## Publicar no GitHub Pages

1. Cria um repositório no GitHub e envia o conteúdo desta pasta para a raiz do repositório.
2. No repositório, abre **Settings → Pages**.
3. Escolhe **Deploy from a branch**, seleciona `main` e `/ (root)`, e guarda.
4. Depois de a página estar publicada, adiciona o respetivo endereço à lista de redirecionamentos permitidos do Supabase.

O GitHub Pages publica ficheiros estáticos. O cadastro de email é prestado pelo Supabase, não pelo GitHub Pages.

## Ficheiros

- `index.html` — estrutura e conteúdo do site.
- `styles.css` — estilos responsivos nas cores da logo.
- `app.js` — autenticação Supabase e área de membro.
- `assets/logo-opee.png` — logo fornecida.

