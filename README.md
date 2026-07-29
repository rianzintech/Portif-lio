# TriForge Tech — Site Institucional

Site institucional da TriForge Tech. HTML, CSS e JS puro. Sem build, sem framework pesado.

## Estrutura

```
site/
├── index.html          → Página inicial
├── solucoes.html       → Soluções
├── oficinas.html       → Sistema para oficinas
├── projetos.html       → Portfólio
├── sobre.html          → Sobre a empresa
├── socios.html         → Sócios fundadores
├── contato.html        → Formulário de contato
├── entrar.html         → Login (em preparação)
├── 404.html            → Página não encontrada
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/style.css
    └── js/main.js
```

## Como rodar localmente

```bash
cd site
python -m http.server 8000
# ou
npx serve .
```

Abre em http://localhost:8000

## Como fazer deploy

Pode ser hospedado em qualquer servidor estático:
- Vercel
- Netlify
- GitHub Pages
- Cloudflare Pages

Basta arrastar a pasta `site/` para qualquer um deles.

## Editar conteúdo

- **Textos**: editar diretamente nos arquivos `.html`
- **Cores e estilos**: `assets/css/style.css` (procure por `:root` ou classes específicas)
- **Logo**: SVG inline no header de cada página
