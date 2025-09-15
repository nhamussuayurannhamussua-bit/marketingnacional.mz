# Site para GitHub Pages

Este diretório contém todos os arquivos necessários para hospedar seu site no GitHub Pages.

## Estrutura dos Arquivos

```
github-pages/
├── index.html          # Página principal do site
├── assets/            # Arquivos CSS e JavaScript compilados
│   ├── index-*.css    # Estilos da aplicação
│   └── index-*.js     # JavaScript da aplicação
├── images/            # Suas imagens e vídeos
├── .nojekyll          # Evita processamento Jekyll do GitHub
└── README.md          # Este arquivo
```

## Como Fazer Deploy no GitHub Pages

### Importante: Duas Opções de Hospedagem

**Opção A: Repositório Pessoal** (usuário.github.io)
- Nome do repositório deve ser: `SEU-USUARIO.github.io`
- Site ficará em: `https://SEU-USUARIO.github.io`
- ✅ Funciona perfeitamente com os arquivos atuais

**Opção B: Repositório de Projeto** (qualquer nome)
- Nome do repositório: qualquer nome (ex: `meu-site`)
- Site ficará em: `https://SEU-USUARIO.github.io/NOME-DO-REPO`
- ✅ Arquivos já foram corrigidos para funcionar nesta opção

### Passos para Deploy

1. **Crie um novo repositório no GitHub**
   - Acesse [github.com](https://github.com) e faça login
   - Clique em "New repository"
   - **Para Opção A**: Nome exatamente `SEU-USUARIO.github.io`
   - **Para Opção B**: Qualquer nome como `meu-site-vendas`
   - Marque como "Public"

2. **Faça upload dos arquivos**
   - Clique em "uploading an existing file"
   - Arraste todos os arquivos desta pasta `github-pages/`
   - Faça commit das mudanças

3. **Ative o GitHub Pages**
   - Vá em Settings > Pages
   - Source: "Deploy from a branch"
   - Branch: "main" ou "master"
   - Folder: "/ (root)"
   - Clique em "Save"

### Opção 2: Usando Git (para desenvolvedores)

```bash
# Navegue até a pasta github-pages
cd github-pages

# Inicialize o repositório
git init
git add .
git commit -m "Primeiro commit do site"

# Conecte ao seu repositório GitHub
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git branch -M main
git push -u origin main
```

## Seu Site Estará Disponível

Após o deploy, seu site ficará acessível em:
`https://SEU-USUARIO.github.io/SEU-REPOSITORIO`

⏰ **Importante**: Pode levar alguns minutos para o site ficar online após o primeiro deploy.

## Atualizações Futuras

Para atualizar o site após fazer mudanças:

1. **No projeto principal**, execute o build:
   ```bash
   npm run build
   ```

2. **Copie os novos arquivos** (sobrescreva os antigos):
   ```bash
   cp -r dist/public/* github-pages/
   ```

3. **Corrija os caminhos** no index.html:
   ```bash
   sed -i 's|"/assets/|"./assets/|g' github-pages/index.html
   ```

4. **Faça upload** dos arquivos atualizados no GitHub

## Observações Importantes

- ⏰ **Tempo de deploy**: 2-10 minutos após o upload
- 🔄 **Cache**: Pode demorar para atualizar, force refresh (Ctrl+F5)
- 📱 **Mobile**: Site é responsivo e funciona em dispositivos móveis
- 🚀 **SPA**: Se usar rotas React, o arquivo 404.html garante navegação correta

---

✅ **Tudo pronto!** Seus arquivos estão organizados e prontos para hospedar no GitHub Pages de forma totalmente gratuita.