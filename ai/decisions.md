# Decisões técnicas

## 2026-08-27 — Limitar a escala tipográfica e antecipar o layout empilhado
- Contexto: a fonte Syne tornava as palavras longas do título maiores que a coluna, causando sobreposição no desktop e overflow no celular; entre 841 e 940 px, a grade de confiança também ultrapassava a tela.
- Decisão: reduzir a escala fluida do `h1`, definir um mínimo compatível com telas de 320 px e usar a composição empilhada até 960 px.
- Alternativas consideradas: quebrar palavras no meio; ocultar o excesso; trocar a fonte de identidade.
- Motivo: preservar leitura, hierarquia e identidade visual sem mascarar conteúdo ou criar cortes artificiais.
- Impacto: primeira dobra mais curta e legível, CTAs desobstruídos e transição segura entre celular, tablet e desktop.
- Riscos/observações: novos títulos em Syne devem ser verificados pelo maior termo indivisível, não apenas pelo tamanho do contêiner.

## 2026-08-25 — Trocar claims imobiliários fictícios por demonstração de conversão
- Contexto: a versão atual declara entregas, garantias e empreendimentos inexistentes.
- Decisão: manter a marca e os ativos como conceito, retirar afirmações factuais não comprovadas e explicar como a página ajuda a vender um empreendimento.
- Alternativas consideradas: manter os números como decoração; remover todas as imagens.
- Motivo: credibilidade comercial exige transparência e conteúdo verificável.
- Impacto: copy, cards, diferenciais, formulário, metadados e rodapé serão ajustados.
- Riscos/observações: não confundir demonstração visual com portfólio de cliente real.
