# Cartão de Perfil — Projeto Frontend Mentor

Esse repositório contém uma solução para o desafio "Profile card component" do Frontend Mentor. É um exercício de HTML e CSS que implementa um cartão de perfil responsivo conforme o design proposto.

## Visão geral

- Projeto: Profile card component
- Objetivo: Praticar layout em CSS (flexbox, tipografia, variáveis de CSS, reset) e organização de arquivos estáticos.
- Status: Concluído (implementação estática pronta para visualização local).

## Estrutura do projeto

Arquivos e pastas principais:

- `index.html` — página principal que contém o markup do cartão de perfil.
- `src/`
  - `css/reset.css` — reset de estilos base.
  - `css/variables.css` — variáveis CSS (cores, fontes, espaçamentos).
  - `css/style.css` — estilos do componente.
  - `images/` — imagens usadas pelo projeto (avatar, favicon, etc.).

## Tecnologias

- HTML5
- CSS3 (variáveis CSS, flexbox)
- Fonte: Kumbh Sans (Google Fonts)

## Como abrir o projeto

Opções para visualizar localmente:

- Abrir o arquivo `index.html` diretamente no navegador (duplo clique ou via explorador de arquivos).

No PowerShell do Windows:

```powershell
Start-Process .\index.html
```

- Servidor HTTP simples (recomendado para evitar problemas com caminhos e políticas de CORS ao carregar fontes/recursos):

```powershell
# Se você tem Python instalado (recomendado)
python -m http.server 8000
# Depois abra http://localhost:8000 no navegador
```

- Ou use a extensão Live Server do VS Code para servir o projeto automaticamente.

## Observações e dicas

- A fonte Kumbh Sans é carregada via Google Fonts no `index.html`. É necessário acesso à internet para carregá-la; caso queira usar offline, baixe a fonte e atualize o CSS.
- Imagens estão em `src/images/`. Se substituir imagens, mantenha os mesmos nomes ou atualize os caminhos no HTML.
- O projeto é estático — não há build step nem dependências.

## Como contribuir

Este projeto é um exercício pessoal. Se quiser sugerir melhorias (ex.: acessibilidade, animações, mobile-first refinements), abra uma issue ou envie um patch.

## Licença

Sem licença especificada (use para fins pessoais/educacionais). Se desejar aplicar uma licença permissiva, recomendo MIT.

---

Arquivo gerado automaticamente com informações básicas do projeto.
