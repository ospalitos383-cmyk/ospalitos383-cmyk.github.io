# Palito Verso — Linktree

Página de links (linktree) da marca **Palito Verso** (@palito_verso). Projeto
**standalone**, independente do StickmanStudio (que é só a ferramenta de edição).
É um site estático — um único `index.html`, sem build nem dependências.

## Estrutura

```
ospalitos-links/
├─ index.html        # a página (HTML + CSS embutidos)
├─ assets/
│  └─ avatar.png     # imagem oficial do perfil (você adiciona)
└─ README.md
```

## Como usar

1. Salve a imagem oficial (arte redonda amarela com os palitinhos) em
   `assets/avatar.png`.
2. Abra o `index.html` no navegador (duplo clique já funciona).

## Redes e contato

Editáveis direto no `index.html` (cada bloco `<a class="link">`):

- Instagram — https://instagram.com/palito_verso
- TikTok — https://www.tiktok.com/@palito_verso
- Facebook — https://www.facebook.com/profile.php?id=61591978767405
- YouTube — https://www.youtube.com/@palito_ve3rso
- Kwai — https://k.kwai.com/u/@palito_verso/0CAsAsmk
- E-mail — ospalitos383@gmail.com

> Ajuste os @ e URLs caso algum perfil tenha nome diferente.

## Publicar (opcional)

Por ser estático, pode subir em qualquer hospedagem gratuita:

- **GitHub Pages**: suba a pasta num repositório e ative Pages.
- **Netlify / Vercel / Cloudflare Pages**: arraste a pasta que já publica.

Para servir localmente (opcional):

```bash
npx serve .
# ou
python -m http.server
```
