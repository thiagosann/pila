# PILA: regras para quem mexe no projeto

PILA junta fotos de documentos em PDF, sem limite de quantidade (o iLovePDF limita em 25). Nasceu na frente Diagnóstico de um escritório de advocacia parceiro (ponto 11 do backlog, problema 4; contexto em `C:\Claude\advocacia-processos`). Leia `LEIA-pila.md` (uso, limites, testes) e `STATUS.md` (estado atual).

## Como é feito
- **Um arquivo só:** `pila.html`, sem bibliotecas, funciona offline. Tudo roda no navegador de quem usa; **nenhuma foto sai do computador** (LGPD). Não adicionar servidor, upload nem dependência externa.
- Uma foto por vez, liberando memória antes da próxima, para não travar computador simples.
- Paleta e fontes da identidade VILAO (preto, rosa neon, roxo; Anton, Inter, JetBrains Mono). Valores em `C:\Claude\vilao\identidade\PALETA-VILAO.html`.
- Ícone: `identidade\icone-pila-vilao.webp` (versão aprovada pelo Thiago) e `icone-rascunho-claude.png` (rascunho em SVG/HTML, fonte em `C:\Claude\vilao\identidade\pila\`).

## Publicação
- O mesmo arquivo foi publicado como artifact do claude.ai (link em `LEIA-pila.md`), **sem** as tags `<!doctype>`, `<html>`, `<head>` e `<body>`. Alterou o `pila.html`? Republique o link e avise o Thiago.
- Rascunho para teste com a equipe; ainda não é uso oficial. Não enviar nada para o cliente sem o OK do Thiago.

## Antes de mudar
1. Teste no navegador com imagens fictícias (nunca documentos reais de cliente).
2. Confira o PDF gerado com leitura estrita (pypdf) e o zip com `unzip -t`.
3. Atualize `LEIA-pila.md` (limites e testes) e `STATUS.md`.
4. Commit pequeno, em português. **Não faça `git push` sem o OK do Thiago.**

## Em PT-BR
Telas, mensagens e comentários em português do Brasil.

@../bravo-contexto/CLAUDE.md
