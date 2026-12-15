# Diagramas T06 — versão preliminar

- `t06-rent-a-car.drawio`: duas páginas editáveis, EA em notação de Chen e modelo relacional.
- `diagrama-ea.pdf` e `modelo-relacional.pdf`: versões vetoriais para o relatório LaTeX.
- `modelo-relacional.puml`: alternativa textual em PlantUML, notação pé de galinha; não substitui o Chen.
- Os ficheiros SVG são pré-visualizações vetoriais.

## Utilização

Colocar estes ficheiros na pasta `diagramas/` do repositório. Abrir o `.drawio` no VS Code com Draw.io Integration, ou em https://app.diagrams.net/ . Se o relatório estiver em `relatorio/`, o caminho `../diagramas/diagrama-ea.pdf` já está previsto no ficheiro LaTeX original. Para inserir o segundo diagrama, usar `\includegraphics[width=\linewidth]{../diagramas/modelo-relacional.pdf}`.

## Hipóteses

O modelo segue as três entidades do relatório inicial: Cliente, Veículo, Aluguer. Os atributos, a participação e as chaves propostas devem ser confirmados. Assumiu-se que clientes e veículos podem existir sem alugueres, cada aluguer tem um cliente e um veículo, e um veículo pode ser alugado várias vezes sem sobreposição. Reservas, manutenção e outros módulos ainda não fazem parte deste modelo inicial. O preço acordado é uma hipótese adicional, não um requisito explícito. A normalização ainda não foi demonstrada.
