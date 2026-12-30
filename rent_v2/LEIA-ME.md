# T06 · Aluguer de automóveis

Esta versão corresponde à **fase conceptual**. A empresa pretende acompanhar clientes, frota e alugueres. O contrato 17 é um exemplo fictício de como conservar o histórico quando uma cliente muda de viatura.

## Por onde começar

1. Abre o [relatório](entrega/T06-Relatorio-EA.pdf). Na página 2 encontras um exemplo de leitura. As páginas 4 e 5 descrevem as entidades e as associações.
2. Segue o percurso do cliente no [diagrama em PDF](diagramas/T06-EA.pdf). A visão geral e as três ampliações descrevem o mesmo modelo. A página 1 reúne as 11 entidades e as 12 associações.
3. Para editar, abre o [ficheiro Draw.io](diagramas/T06-EA.drawio) no diagrams.net. Cada vista tem um separador.
4. Para escrever em conjunto, usa a [versão Markdown das entidades e associações](apoio/entidades-e-associacoes.md). Para ensaiar, segue o [guião da apresentação](apoio/defesa.md).

## Rever com a formadora

O ponto 3 do enunciado inclui também o mapeamento e a normalização. O programa da unidade curricular indica estes conteúdos na página 7 da apresentação da formadora, sem os associar a uma aula específica. Esta versão termina na fase conceptual. A data indicada no enunciado para a apresentação e a entrega do trabalho é 11 de janeiro de 2027.

## Compilar o relatório

Mantém o [ficheiro principal](T06-EA.tex), a pasta diagramas e a pasta fontes no mesmo diretório. No Overleaf podes importar este ZIP, escolher T06-EA.tex como documento principal e usar XeLaTeX. Compila duas vezes para atualizar o índice e as referências. O PDF do relatório compilado na raiz fica separado do PDF dos diagramas na pasta diagramas.

Em PowerShell, com uma distribuição de LaTeX instalada, abre a pasta que contém o ficheiro principal e executa os comandos seguintes.

~~~powershell
xelatex -interaction=nonstopmode -halt-on-error T06-EA.tex
xelatex -interaction=nonstopmode -halt-on-error T06-EA.tex
~~~

Se alterares um diagrama, atualiza a visão geral e a respetiva vista de detalhe. Exporta os quatro separadores juntos para PDF, na ordem original, com as páginas na horizontal e sem margem extra. Substitui apenas o PDF dentro da pasta diagramas e volta a compilar.

As fontes IBM Plex Sans seguem incluídas com a respetiva [licença OFL](fontes/OFL.txt).
