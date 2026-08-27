# Registro de sessões

## [2026-08-27 16:22 -03:00] Sessão
- Objetivo: corrigir exclusivamente a quebra visual do site ATIVA publicado.
- O que foi feito: reprodução do problema em produção, ajuste da escala do título, ampliação do breakpoint responsivo para tablets e nova publicação canônica.
- Arquivos principais alterados: `index.html`, `ai/tasks.md`, `ai/current_state.md`, `ai/architecture.md`, `ai/decisions.md` e `ai/session_log.md`.
- Validações executadas: inspeção visual em desktop e celular; larguras 320, 360, 375, 768, 840, 841, 900, 960, 961, 1024, 1440 e 1920 px; ausência de sobreposição, overflow, imagens quebradas e erros no console; menu móvel e CTAs conferidos; deploy `dpl_D2b22tkr9Wz8utSeDH5iUz29rvWV` em estado `READY` e domínio canônico validado.
- Decisões tomadas: manter a fonte Syne, limitar sua escala e empilhar as grades até 960 px.
- Pendências: nenhuma nesta correção.
- Próximo passo recomendado: acompanhar o ATIVA junto dos demais cases sem alterar esta composição tipográfica sem nova checagem responsiva.

## [2026-08-25 17:35 -03:00] Sessão
- Objetivo: transformar ATIVA em uma demonstração imobiliária convincente e honesta.
- O que foi feito: reconstrução integral, nova narrativa comercial, remoção de claims fictícios, CTAs VORO e otimização das imagens usadas.
- Arquivos principais alterados: `index.html`, derivados WebP e documentação em `ai/`.
- Validações executadas: desktop 1440 px, mobile 375 px, imagens, links, overflow e verificação canônica em produção.
- Decisões tomadas: conteúdo essencial sempre visível; masters PNG preservados e WebP servidos na página.
- Pendências: nenhuma nesta etapa.
- Próximo passo recomendado: acompanhar cliques originados com `conceito=ativa`.
