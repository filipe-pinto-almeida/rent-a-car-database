# T06 · Aluguer de automóveis

## Um veículo por aluguer

A empresa escolhe a matrícula no levantamento. Cada aluguer utiliza uma única viatura. A mesma viatura pode servir vários clientes em períodos distintos. O modelo tem dez entidades e onze associações.

Um aluguer pode ter zero ou vários sinistros. Cada sinistro pertence a um só aluguer. A matrícula é conhecida através desse contrato. Consideram-se apenas ocorrências durante o período de aluguer. O modelo deixa de fora a substituição de carro no mesmo contrato.

## Para editar

1. Abre o [ficheiro principal](T06-EA.tex). No início podes alterar o tema, o curso, a data e os autores.
2. Edita o capítulo pretendido na pasta **seccoes**. Por exemplo, para alterar uma ligação, abre [03-associacoes.tex](seccoes/03-associacoes.tex). A legenda, os participantes e a explicação estão escritos em linhas separadas.
3. Escolhe **pdfLaTeX** e compila duas vezes. A segunda compilação atualiza os números do índice. O PDF do relatório fica na raiz do projeto. A pasta **entrega** conserva a versão revista.
4. No Overleaf, importa diretamente o ZIP, escolhe **T06-EA.tex** como documento principal e confirma o compilador **pdfLaTeX**. Não é preciso instalar fontes à parte. O documento usa Latin Modern através do pacote lmodern do TeX.

No computador, abre a pasta que contém o ficheiro principal. Com uma distribuição de LaTeX instalada, estes comandos produzem o relatório.

~~~powershell
pdflatex -interaction=nonstopmode -halt-on-error T06-EA.tex
pdflatex -interaction=nonstopmode -halt-on-error T06-EA.tex
~~~

## Comandos mais usados

- O texto depois de % é um comentário para quem está a editar.
- Escreve uma linha em branco para começar outro parágrafo.
- Usa \section{Título} para um capítulo numerado e \subsection*{Título} para um subtítulo.
- Usa \textbf{texto} para negrito e \textit{texto} para itálico.
- Escreve \% para uma percentagem e \_ para o traço inferior. O sinal ~ mantém duas palavras ou um valor e a sua unidade na mesma linha.
- O comando \associacao recebe o verbo, as duas ou três entidades com os seus limites e a regra escrita em português.

O [estilo comentado](formato/estilo.tex) explica as opções gráficas e os comandos próprios. A [capa](formato/capa.tex) usa as duas imagens institucionais da página 1 da apresentação da formadora, guardadas na pasta imagens. O [exemplo de Chen](formato/exemplo.tex) contém os comentários do desenho da página 2.

## Diagramas e revisão

Abre as quatro vistas no [Draw.io](diagramas/T06-EA.drawio). Se alterares uma ligação, verifica a vista geral e a respetiva vista de detalhe. Exporta os quatro separadores juntos para [PDF](diagramas/T06-EA.pdf), por ordem, sem margens extra. Substitui apenas esse PDF dentro de **diagramas** e recompila o relatório. O LaTeX inclui o PDF exportado. Não lê o ficheiro Draw.io.

O [texto em Markdown](apoio/entidades-e-associacoes.md) e o [guião da defesa](apoio/defesa.md) são cópias de apoio. Não participam na compilação. Se alterares o modelo, revê também esses dois ficheiros.

Este projeto cobre a fase conceptual do trabalho. O ponto 3 do enunciado inclui também o mapeamento e a normalização, que ficam fora desta versão. Os valores do exemplo são fictícios e o esforço é uma estimativa.
