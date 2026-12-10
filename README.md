# OPEE — o futuro da escola começa contigo

Site da Organização de Preservação de Espaços Verdes Escolares, com visual responsivo, logótipo fornecido e os slogans **“Escola limpa OPEE de ti”** e **“O futuro da escola começa contigo”**.

O site inclui navegação por Início, Missão, Como funciona, Impacto, Dúvidas e A minha conta, além de uma área de membro protegida por login. A área de membro e o saldo são demonstrativos: o site não reconhece latas, não está ligado a cartões escolares e não movimenta dinheiro.

## Cadastro e login reais

O site está preparado para Supabase Auth. Sem credenciais, os formulários mostram que a configuração está pendente. Para ativar o registo, início de sessão e reposição de palavra-passe:

1. Cria um projeto no Supabase e abre **Authentication → Providers → Email**.
2. Copia a **Project URL** e a chave **publishable/anon** nas definições da API.
3. Preenche `supabaseUrl` e `supabaseAnonKey` no objeto `OPEE_CONFIG` em `app.js`.
4. Em **Authentication → URL Configuration**, acrescenta o endereço publicado em **Site URL** e **Redirect URLs**.
5. O Supabase pode exigir confirmação do email antes do primeiro acesso, conforme as definições do projeto.

A chave publishable/anon pode estar no frontend, mas configura as regras de segurança antes de adicionares dados pessoais. **Nunca** coloques uma chave `service_role`/secret no site.

## Publicar no GitHub Pages

O código fonte está no repositório público [ylitch288-spec/OPEE](https://github.com/ylitch288-spec/OPEE). Para publicar o site:

1. Abre **Settings → Pages** no repositório.
2. Em **Build and deployment**, escolhe **Deploy from a branch**.
3. Escolhe `main` e `/ (root)`, e guarda.
4. Quando o endereço estiver ativo, acrescenta-o aos redirecionamentos permitidos do Supabase.

O GitHub Pages publica ficheiros estáticos. O cadastro de email é prestado pelo Supabase, não pelo GitHub Pages.

## Ficheiros

- `index.html` — secções e conteúdo do site.
- `styles.css` — estilos responsivos nas cores da logo.
- `app.js` — navegação, formulário e autenticação Supabase.
- `assets/logo-opee.png` — logo fornecida.
