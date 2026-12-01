# Meu primeiro CI/CD – GitHub Actions + Cloudflare Pages

Site HTML + pipeline (`.github/workflows/ci.yml`) com 4 jobs: Setup → Validação → Build → Deploy.
O deploy real é feito pelo Cloudflare Pages conectado ao repositório.

## Passo a passo
1. `git init && git add . && git commit -m "Initial commit"`
2. Criar repositório vazio no GitHub (nome: `meu-site-devops`) e rodar:
   `git remote add origin https://github.com/SEU-USUARIO/meu-site-devops.git`
   `git branch -M main && git push -u origin main`
3. GitHub → aba **Actions**: o pipeline roda sozinho.
4. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → escolher o repositório.
   Framework preset: **None** · Build command: **(vazio)** · Build output directory: **/**
5. Copiar a URL `https://meu-site-devops.pages.dev` (essa é a entrega).

## Roteiro do vídeo (mostrar tela)
1. Explicar o fluxo: push → GitHub Actions (CI) → Cloudflare Pages (CD) → site.
2. Abrir `ci.yml` e explicar os 4 jobs e o `needs` (dependência entre etapas).
3. Abrir o site no ar (versão 1.0).
4. Fazer a alteração real: em `index.html` trocar `Versão 1.0` por `Versão 1.1` e o `<h1>`.
   `git add . && git commit -m "Atualiza versão do site" && git push`
5. GitHub → Actions: mostrar os jobs rodando e ficando verdes.
6. Cloudflare → Deployments: mostrar o novo deploy. Recarregar o site: versão 1.1.
7. (Opcional) Teste de falha: renomear `index.html`, dar push e mostrar a **Validação** falhando.
   Depois reverter (`git revert HEAD` + push).
