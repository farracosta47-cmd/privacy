# Plataforma de assinaturas com Pix

Projeto estático (HTML/JS) com Supabase para login administrativo, banco de dados e upload de imagens.

## O que esta versão faz
- Página pública com perfil, capa, avatar, redes sociais e planos.
- Botão de plano mostra a chave Pix cadastrada e permite copiar.
- Painel protegido por login Supabase.
- Edições do perfil e planos são gravadas no Supabase e ficam visíveis para todos.
- Upload de capa, avatar e fotos públicas para Supabase Storage.

## 1. Criar projeto Supabase
1. Acesse https://supabase.com e crie um projeto.
2. Abra SQL Editor > New query.
3. Copie e execute todo o conteúdo de `supabase/schema.sql`.
4. Em Project Settings > API, copie Project URL e anon/public key (ou publishable key).
5. Cole os valores em `config.js`.

## 2. Criar o administrador
1. No Supabase, abra Authentication > Users.
2. Crie um usuário com seu e-mail e uma senha forte.
3. Copie o UUID desse usuário.
4. No SQL Editor, execute:
   `insert into public.site_admins (user_id) values ('COLE-O-UUID-AQUI');`
5. Não habilite cadastro público de usuários. Crie administradores manualmente.

## 3. Testar localmente
Abra o projeto com um servidor local (por exemplo, VS Code com Live Server). Não abra `index.html` diretamente como arquivo, pois os módulos JavaScript podem ser bloqueados pelo navegador.

## 4. Publicar no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie `index.html`, `config.js` e a pasta `supabase`.
3. Vá em Settings > Pages.
4. Escolha Deploy from a branch, branch `main`, pasta `/root`.
5. Salve e aguarde a URL de publicação.

## 5. Segurança e limites
- A anon/publishable key é pública por natureza; a segurança depende das políticas RLS deste projeto.
- NUNCA use a `service_role` key no navegador ou no GitHub.
- A aplicação nesta versão é para um perfil principal (um criador) e galeria pública de imagens.
- Vídeos, conteúdo exclusivo com URLs protegidas, múltiplos criadores, edição/remoção de mídias e confirmação de pagamentos não estão implementados nesta primeira entrega.
- O site apenas exibe e copia a chave Pix. Não verifica nem confirma pagamentos.
- Não armazene conteúdo sem autorização. Use controles adequados de consentimento, privacidade e idade quando aplicável.

## Arquivos
- `index.html`: interface e lógica do site.
- `config.js`: URL e chave pública do Supabase.
- `supabase/schema.sql`: tabelas, políticas RLS, bucket e função de administrador.
