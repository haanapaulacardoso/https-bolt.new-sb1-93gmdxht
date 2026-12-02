# Portfólio profissional — Ana Paula Dias Cardoso

Portfólio profissional responsivo desenvolvido em HTML5, CSS3 e JavaScript puro, sem frameworks ou serviços externos de hospedagem.

## Arquivos

- `index.html` — página completa do portfólio.
- `README.md` — documentação do projeto e instruções de publicação.

## Pré-requisitos

Você precisa apenas de uma conta no GitHub e dos arquivos deste projeto.

## Como visualizar localmente

1. Baixe ou clone o projeto.
2. Abra o arquivo `index.html` diretamente no navegador.
3. Para testar em servidor local, use a extensão Live Server do VS Code ou execute:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

## Criar o repositório no GitHub

1. Entre em `https://github.com` e faça login.
2. Clique no botão **+** no canto superior direito e selecione **New repository**.
3. Informe um nome, por exemplo: `ana-paula-portfolio`.
4. Escolha a visibilidade **Public** para usar o GitHub Pages sem custo.
5. Opcionalmente, marque **Add a README file**; o README deste projeto já pode ser enviado posteriormente.
6. Clique em **Create repository**.

## Adicionar os arquivos

### Pela interface do GitHub

1. Abra o repositório criado.
2. Clique em **Add file** → **Upload files**.
3. Envie `index.html` e `README.md`.
4. Adicione uma mensagem de commit e clique em **Commit changes**.

### Pelo Git

Na pasta do projeto:

```bash
git init
git add index.html README.md
git commit -m "Cria portfólio profissional"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/ana-paula-portfolio.git
git push -u origin main
```

Substitua `SEU-USUARIO` pelo seu nome de usuário do GitHub.

## Publicar no GitHub Pages

1. Abra o repositório no GitHub.
2. Acesse **Settings**.
3. No menu lateral, clique em **Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Em **Branch**, escolha `main`.
6. Em **Folder**, escolha `/ (root)`.
7. Clique em **Save**.

Aguarde alguns minutos. O GitHub mostrará o endereço público em Settings → Pages, normalmente no formato:

```text
https://SEU-USUARIO.github.io/ana-paula-portfolio/
```

Se o repositório tiver exatamente o nome `SEU-USUARIO.github.io`, o endereço será:

```text
https://SEU-USUARIO.github.io/
```

## Compartilhar o portfólio

Copie o endereço público exibido no GitHub Pages e compartilhe-o em currículos, LinkedIn, mensagens profissionais e processos seletivos.

## Atualizar o site

1. Abra o projeto local ou abra `index.html` no próprio GitHub.
2. Altere apenas as informações desejadas no HTML.
3. Confirme o conteúdo em uma prévia local.
4. Envie a alteração para a branch `main`.
5. Aguarde o GitHub Pages publicar a nova versão.

Para currículos atualizados, mantenha consistência entre a página, o currículo enviado e as informações profissionais apresentadas em entrevistas.

## Recursos implementados

- Navegação responsiva.
- Estrutura HTML semântica.
- Menu adaptável para celulares.
- Navegação suave.
- Botões de e-mail e telefone.
- Links sociais seguros em nova aba.
- Salvamento ou impressão em PDF pelo navegador.
- Ano do rodapé atualizado automaticamente.
- Animações leves respeitando preferência de movimento reduzido.
