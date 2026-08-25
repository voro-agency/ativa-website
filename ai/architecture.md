# Arquitetura

- `index.html`: aplicação inteira, com estrutura semântica, estilos, formulário e animações GSAP.
- Imagens na raiz: masters PNG preservados e derivados WebP usados pela página para entrega leve.
- `.vercel/project.json`: vínculo de publicação existente.
- Convenção: conteúdo e layout funcionam sem CDN ou JavaScript; movimento é progressivo.
