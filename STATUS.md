# PILA: status

Atualizado em 25/11/2026.

**Estado:** rascunho funcional (`pila.html`), testado só com imagens fictícias. Ainda não está em uso oficial.

## Feito
- Junta fotos em PDF A4 (um PDF só, ou um PDF por foto em .zip ou separados), reordena arrastando, nome automático, tamanho Leve/Normal/Alta, colorido ou P&B.
- Testado com 700 fotos (332 MB) com CPU 4x mais lenta: 3 min 11 s (detalhes em `LEIA-pila.md`).
- Visual com a identidade VILAO.
- Ícone aprovado em `identidade\icone-pila-vilao.webp`.

- 24/11: soltar arquivos/pasta em qualquer parte da página (antes só valia dentro do quadro). Testado com drop simulado de 3 imagens fictícias; falta testar arrastando do Explorador de verdade. **Link do claude.ai ainda não republicado.**

- 25/11: nova versão (1,4 MB, com leitores de HEIC e TIFF embutidos) publicada na Vercel: **https://pila-snowy.vercel.app** (projeto `pila`, equipe `bravo-home`; pasta `site\`; `noindex` por cabeçalho). Versão anterior em `C:\Claude\_backups\pila-antes-2026-11-25.html`. Para republicar: copiar `pila.html` para `site\index.html` e rodar `vercel deploy --prod --scope bravo-home`.

## Pendente
- [A CONFIRMAR] tempo num computador do comercial e download pelo link do claude.ai, no primeiro uso real.
- Fotos HEIC do iPhone podem não abrir no Windows (avisa quais ficaram de fora).
- Decidir se vira ferramenta oficial do escritório parceiro e se entra como produto/template da Bravo (escala).
- Arrastar para reordenar não funciona no celular.

## Dependências cruzadas
- Origem: `C:\Claude\advocacia-processos` (diagnóstico, ponto 11 do backlog).
- Identidade: `C:\Claude\vilao\identidade\PALETA-VILAO.html`.
