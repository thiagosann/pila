# PILA: como usar

O PILA junta fotos de documentos em PDF, sem o limite de 25 do iLovePDF. Ponto 11 do backlog (problema 4 do diagnóstico). **Rascunho para teste com a equipe; ainda não está em uso oficial.** Paleta: identidade VILAO (preto, rosa neon, roxo).

## Dois jeitos de abrir
- **Arquivo no computador** (recomendado para o comercial: não precisa de login nem de internet). Copie `pila.html` para a Área de Trabalho e dê dois cliques; abre no Chrome ou no Edge.
- **Link no claude.ai:** https://claude.ai/artifact/J8tATNX9ySVFUctgDVC29h. Só abre para quem recebeu o compartilhamento (menu Compartilhar da página). Ao baixar, o claude.ai pede para confirmar. As fotos continuam sendo processadas no navegador de quem usa.
- A versão do link é este mesmo arquivo sem as tags `<!doctype>`, `<html>`, `<head>` e `<body>`, que o claude.ai acrescenta ao publicar. Alterou o arquivo? Republique o link.

## Usar
1. **Fotos:** escolha as fotos ou a pasta, ou arraste-as do Explorador para **qualquer parte da página** (aparece um aviso "Solte as fotos ou a pasta aqui"). Aparecem em miniatura, numeradas.
   - A ordem das miniaturas é a ordem das páginas. **Arraste** uma miniatura para mudar o lugar dela. Com o teclado: clique na miniatura e use as setas ← →.
   - O **×** tira a foto. "Ordenar pelo nome" e "Ordenar pela data" refazem a ordem inteira.
2. **Ajustes:**
   - **Nome:** já vem com o nome da primeira foto. Só muda se alguém escrever outro. Se apagar o campo, volta ao automático.
   - **Dividir: Não** = todas as fotos num PDF só. **Sim** = um PDF para cada foto, cada um com o nome da sua foto.
   - **Baixar** (só aparece com Dividir: Sim):
     - **Compactado (.zip)**, o padrão: um arquivo com todos os PDFs. No Windows: botão direito no .zip → "Extrair tudo".
     - **Separados**: os PDFs vão um a um para a pasta Downloads. Na primeira vez, o navegador pergunta se pode baixar vários arquivos; clique em **Permitir**. Pelo link do claude.ai, cada PDF pede uma confirmação; com muitas fotos, use Compactado.
   - **Tamanho:** Leve (recomendado), Normal ou Alta. **Cor:** colorido ou preto e branco (arquivo menor).
3. **Gerar:** o arquivo vai para a pasta **Downloads**.

## O que ele faz por dentro
- Processa uma foto por vez e libera a memória antes da próxima, para não travar computador simples. As miniaturas só são feitas para as fotos que aparecem na tela.
- Reduz e comprime cada foto (Leve: lado maior com 1600 px). Endireita a foto tirada de lado; foto deitada vai para página deitada. Folha A4.
- **Privacidade:** nada é enviado para site nenhum (LGPD). As fontes do visual vêm do Google Fonts quando há internet; sem internet, usa as fontes do Windows.

## Limites conhecidos
- **Fotos HEIC do iPhone** podem não abrir no Windows. A miniatura mostra "não abre", e o aviso final lista quais ficaram de fora.
- Não junta PDFs já existentes nem lê texto (OCR).
- Arrastar para reordenar funciona com mouse; no celular, não.
- Navegador: Chrome ou Edge atualizados. Não testado no Firefox nem em Windows antigo.

## Testes (24/11/2026, só com imagens fictícias geradas aqui)
| Caso | Resultado |
|---|---|
| 60 fotos + 1 HEIC inválido + 1 .txt, arrastar a foto 15 (deitada) para o 1º lugar, Dividir: Não | `IMG_15.pdf`, 60 páginas, 1ª página deitada. HEIC avisado; .txt ignorado. Nome automático, nome editado mantido ao reordenar, nome apagado voltou ao automático |
| 60 fotos, Dividir: Sim | `IMG_1.zip` com 60 PDFs (`IMG_1.pdf` ... `IMG_60.pdf`), 5 s |
| 60 fotos, Dividir: Sim, Baixar: Separados | 60 downloads (`IMG_1.pdf` ... `IMG_60.pdf`), todos válidos, 5,7 s |
| **700 fotos (332 MB), Dividir: Sim, CPU 4x mais lenta** | `F_1.zip` com 700 PDFs de 1 página, 41 MB, 3 min 11 s |
| Versão anterior: 700 fotos num PDF só, CPU 4x mais lenta | 700 páginas, 41 MB, 2 min 51 s |

PDFs conferidos com pypdf (leitura estrita); zip conferido com `unzip -t` e zipfile. O tempo num computador do comercial e o download pelo link ficam [A CONFIRMAR] no primeiro uso.
