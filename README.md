# T06 — Empresa de Aluguer de Automóveis

Projeto de modelação de uma base de dados relacional para uma empresa de aluguer de automóveis (Rent-a-Car).

| Informação | Detalhe |
| --- | --- |
| Curso | CET — Tecnologias e Programação de Sistemas de Informação |
| Unidade curricular | UC00602 — Modelar Bases de Dados Relacionais |
| Tema | T06 — Empresa de aluguer de carros |
| Repositório sugerido | `t06-rent-a-car` |
| Autor(es) | A preencher |
| Entrega e apresentação | 11 de janeiro de 2027, via Moodle |
| Formadora | Ana Paula Gomes de Sousa Pinto Guimarães |
| Duração da UC | 25 horas |
| Avaliação | Trabalho prático — 100% |
| Estado | Fase inicial — levantamento de requisitos |

## 1. Objetivo do trabalho

Projetar uma base de dados relacional que permita gerir a frota automóvel, os clientes e o aluguer de veículos de uma empresa de Rent-a-Car.

De acordo com o enunciado, o projeto deve incluir:

- Diagrama Entidade-Associação (EA).
- Mapeamento do modelo EA para o modelo relacional.
- Normalização da base de dados.
- Relatório ou apresentação que documente as fases, decisões, dependências, funcionalidades, limitações e estimativa de trabalho.
- Defesa das soluções e opções tomadas.

O trabalho pode ser individual ou realizado em grupo de dois elementos, no máximo. Nesta fase, o objetivo é **modelar os dados**, não desenvolver uma aplicação completa. O enunciado não exige explicitamente a implementação em SQL nem uma interface gráfica.

## 2. Como começar

A primeira tarefa não é criar tabelas. É compreender o funcionamento da empresa e identificar que informação precisa de ser guardada.

A sequência de trabalho proposta é:

```text
Compreender o problema
        ↓
Levantar requisitos e regras de negócio
        ↓
Identificar entidades e atributos
        ↓
Definir associações e cardinalidades
        ↓
Construir o diagrama EA
        ↓
Mapear para o modelo relacional
        ↓
Normalizar e validar o modelo
        ↓
Documentar e preparar a apresentação
```

As decisões abaixo são propostas de trabalho, não requisitos adicionais impostos pela professora. O roteiro segue o enunciado e os quatro PDF disponibilizados.

### 2.1. Distinguir as fases do projeto

Segundo o PDF *BD — Introdução*, página 20:

| Nível | Finalidade | Aplicação ao T06 |
| --- | --- | --- |
| Mundo real (minimundo) | Compreender a realidade da organização. | Descrever como funciona a empresa de aluguer. |
| Modelo concetual | Representar os dados e os relacionamentos, independentemente do SGBD. | Diagrama EA/ER, na notação de Chen. |
| Modelo lógico | Definir a estrutura dos dados segundo o modelo escolhido, independentemente do SGBD. | Relações, atributos e chaves. |
| Modelo físico | Definir estruturas de armazenamento dependentes do SGBD. | Implementação futura, se solicitada. |

Não confundir a construção do diagrama EA com a criação de tabelas SQL. Nesta fase, não precisamos de escolher um SGBD.

## 3. Fase 1 — Levantamento de requisitos

### 3.1. Delimitar o problema

O enunciado identifica três áreas obrigatórias: frota automóvel, clientes e alugueres.

Antes de adicionar outras funcionalidades, responder às seguintes perguntas, como se estivéssemos a entrevistar o responsável da empresa:

| Área | Perguntas para investigar |
| --- | --- |
| Clientes | Que dados são necessários para registar um cliente? Como é identificado? |
| Frota | Que dados identificam um automóvel? Como se sabe se está disponível? |
| Alugueres | Que informação é registada quando um automóvel é alugado? Quando começa e termina um aluguer? |
| Disponibilidade | Como impedir que um veículo tenha dois alugueres incompatíveis nas mesmas datas? |
| Histórico | É necessário consultar os alugueres anteriores de cada cliente e veículo? |
| Preços | Como é definido o preço de um aluguer? O preço acordado deve ficar registado? |

### 3.2. Identificar requisitos funcionais

Um requisito funcional descreve algo que o sistema deve permitir fazer.

Exemplos iniciais a validar:

- **RF01:** Registar e consultar clientes.
- **RF02:** Registar e consultar veículos da frota.
- **RF03:** Registar um aluguer de um veículo a um cliente.
- **RF04:** Consultar a disponibilidade dos veículos para um período.
- **RF05:** Registar a devolução de um veículo.
- **RF06:** Consultar o histórico de alugueres.

### 3.3. Identificar regras de negócio

Uma regra de negócio define uma condição ou restrição que deve ser respeitada.

| Código | Regra proposta | Estado |
| --- | --- | --- |
| RN01 | Cada aluguer está associado a um cliente. | Por validar |
| RN02 | Cada aluguer está associado a um veículo, assumindo um contrato por veículo. | Por validar |
| RN03 | Um cliente pode realizar vários alugueres ao longo do tempo. | Por validar |
| RN04 | Um veículo pode ser alugado várias vezes ao longo do tempo. | Por validar |
| RN05 | O período de aluguer deve ter datas válidas e não pode sobrepor-se a outro aluguer ativo do mesmo veículo. | Por validar |

**Exercício:** completar estas regras, decidir como funciona a empresa e justificar cada escolha. Se uma regra mudar, o modelo poderá ter de mudar também.

### 3.4. Controlar o âmbito

Reservas, pagamentos, funcionários, manutenção, categorias de veículos e agências são possíveis extensões. Não são expressamente exigidas pelo tema e só devem ser incluídas se tiverem uma utilidade clara e forem compatíveis com o tempo e a matéria lecionada.

## 4. Fase 2 — Entidades e atributos

Uma entidade representa algo sobre o qual queremos guardar informação. Um atributo representa uma característica dessa entidade.

Para começar, investigar três entidades candidatas:

| Entidade candidata | O que representa |
| --- | --- |
| Cliente | Pessoa que aluga um veículo. |
| Veículo | Automóvel pertencente à frota. |
| Aluguer | Registo de um aluguer realizado. |

Estas entidades ainda não constituem o modelo final.

Para cada entidade:

1. Definir o que representa e por que motivo é necessária.
2. Identificar os seus atributos.
3. Identificar os atributos que permitem distinguir inequivocamente cada ocorrência.
4. Verificar se algum atributo pertence, na realidade, a outra entidade.
5. Justificar as escolhas.

De acordo com *BD — Diagrama ER*, páginas 5–13, identificar também:

- O domínio: conjunto de valores possíveis de um atributo.
- Atributos simples ou compostos.
- Atributos monovalorados ou multivalorados.
- Atributos armazenados ou derivados.
- Atributos que podem assumir `NULL` quando o valor é desconhecido ou não aplicável.
- Chaves candidatas e chave primária escolhida.

As entidades fracas, apresentadas nas páginas 32–35, devem ser consideradas apenas se o problema exigir uma entidade identificada pela chave de outra entidade e pela sua chave parcial. Não é necessário inventar uma entidade fraca para demonstrar a matéria.

Exemplo de ficha a preencher:

| Campo | Resposta |
| --- | --- |
| Entidade | |
| Finalidade | |
| Atributos | |
| Identificador (chave primária) | |
| Outras chaves candidatas | |
| Regras relacionadas | |

Para detalhar os atributos, usar uma ficha adicional:

| Atributo | Domínio | Classificação | Aceita NULL? | Justificação |
| --- | --- | --- | --- | --- |
| A preencher | A preencher | A preencher | A preencher | A preencher |

## 5. Fase 3 — Associações e cardinalidades

Identificar como as entidades se relacionam e quantas ocorrências de uma entidade podem estar associadas a ocorrências de outra.

Perguntas a responder:

- Um cliente pode existir sem ter efetuado qualquer aluguer?
- Quantos clientes podem estar associados a um aluguer?
- Um veículo pode existir na frota sem nunca ter sido alugado?
- Quantos veículos podem estar associados a um aluguer?

As respostas devem resultar das regras de negócio e não apenas do desenho do diagrama.

Segundo o PDF *BD — Diagrama ER*, páginas 14–31 e 36, para cada relacionamento devemos identificar:

- O nome do relacionamento (por exemplo, um verbo que descreva a associação).
- As entidades participantes e eventuais atributos próprios do relacionamento.
- O grau: unário, binário ou ternário, conforme as entidades envolvidas.
- A cardinalidade máxima: 1:1, 1:N, N:1 ou M:N.
- A participação: total (obrigatória) ou parcial (opcional).

A notação `(min,max)`, apresentada na página 30, permite explicitar a participação mínima e máxima. As escolhas devem ser coerentes com as regras de negócio. Não confundir grau de um relacionamento no modelo ER com grau de uma relação no modelo relacional.

| Relacionamento | Entidades | Grau | Cardinalidade | Participação | Justificação |
| --- | --- | --- | --- | --- | --- |
| A preencher | A preencher | A preencher | A preencher | A preencher | A preencher |

## 6. Fase 4 — Diagrama Entidade-Associação (EA)

Construir o diagrama conceptual depois de identificar as entidades, os atributos, as associações e as cardinalidades.

- Utilizar a notação de Chen, ilustrada nos exemplos da professora (páginas 16, 25, 31, 35 e 37 do PDF *BD — Diagrama ER*).
- Identificar as entidades e os respetivos identificadores.
- Representar os atributos, as associações e as cardinalidades conforme essa notação.
- Confirmar que todas as regras de negócio relevantes estão contempladas ou documentadas.
- Guardar o ficheiro editável e, se possível, uma exportação para consulta.

### 6.1. Formas geométricas para utilizar no Draw.io

| Elemento | Representação |
| --- | --- |
| Entidade | Retângulo |
| Atributo | Elipse ligada à entidade ou ao relacionamento |
| Chave primária | Nome do atributo sublinhado |
| Relacionamento | Losango |
| Cardinalidade máxima | Valores 1, N ou M junto às ligações, como nos exemplos das páginas 25–27 |
| Participação total | Linha dupla |
| Participação parcial | Linha simples |
| Entidade fraca | Retângulo duplo |
| Relacionamento identificador de uma entidade fraca | Losango duplo |
| Chave parcial de entidade fraca | Nome do atributo com sublinhado tracejado |

As formas de entidade fraca e relacionamento identificador aparecem nos exemplos das páginas 35 e 37. Utilizar apenas as formas adequadas ao modelo; os exemplos da professora são a referência visual. O formato `.drawio` é uma opção de trabalho no VS Code, não uma obrigação da UC.

**Atenção:** algumas regras, como a ausência de sobreposição de datas, podem precisar de validação adicional e não ficam garantidas apenas pelas cardinalidades.

## 7. Fase 5 — Modelo relacional

Transformar o diagrama EA no modelo relacional, seguindo as regras de mapeamento lecionadas.

- Identificar as relações e os seus atributos.
- Definir as chaves primárias e estrangeiras, quando aplicável.
- Mapear as associações de acordo com as suas cardinalidades.
- Verificar a integridade referencial e as restrições de unicidade relevantes.
- Justificar as decisões tomadas.

### 7.1. Terminologia do modelo relacional

Com base no PDF *BD — Modelo Relacional*, páginas 5–11:

| Termo | Significado |
| --- | --- |
| Relação | Tabela |
| Atributo | Coluna com nome |
| Tuplo | Linha de uma relação |
| Domínio | Conjunto de valores permitidos para um ou mais atributos |
| Grau da relação | Número de atributos (colunas) |
| Cardinalidade da relação | Número de tuplos (linhas) |
| Superchave | Atributo ou conjunto de atributos que identifica unicamente um tuplo |
| Chave candidata | Superchave mínima, sem atributos desnecessários |
| Chave composta | Chave constituída por mais do que um atributo |
| Chave primária | Chave candidata selecionada para identificar os tuplos |
| Chave externa ou estrangeira | Atributo ou conjunto de atributos que referencia uma chave candidata de uma relação |

A cardinalidade de uma relação (número de linhas) não tem o mesmo significado que a cardinalidade de um relacionamento ER (1:1, 1:N, M:N).

### 7.2. Representação e integridade

As páginas 13–14 do PDF mostram o exemplo ALUNO — INSCRIÇÃO — CADEIRA: chaves primárias sublinhadas e chaves externas assinaladas por setas para as relações referenciadas. Seguir esta apresentação na construção do esquema relacional do T06.

Usar, por exemplo, a estrutura genérica `ENTIDADE(atributo1, atributo2, ...)`, indicando de forma inequívoca as chaves primárias e externas. Nos diagramas e no relatório, utilizar o sublinhado das chaves primárias, tal como na aula.

Verificar as restrições de integridade demonstradas nas páginas 15–16:

- **Entidade:** nenhum componente da chave primária pode ser nulo.
- **Chave:** os valores da chave devem identificar os tuplos de forma única.
- **Domínio:** os valores devem respeitar o domínio definido.
- **Referencial:** uma chave externa deve referenciar um valor existente ou assumir `NULL`, quando permitido.

O PDF apresenta exemplos de relações e chaves externas, mas ainda não inclui uma exposição completa das regras de mapeamento para todos os tipos de relacionamentos. Confirmar essas regras nos próximos materiais da professora.

Não confundir o diagrama concetual EA com o esquema relacional: são duas representações de fases diferentes do projeto.

## 8. Fase 6 — Normalização e validação

A normalização é obrigatória segundo o enunciado e está prevista na página 7 do PDF *Apresentação*. No entanto, os quatro PDF recebidos não incluem ainda uma explicação detalhada das formas normais ou do procedimento de normalização. Não se deve apresentar como matéria confirmada aquilo que ainda não foi fornecido.

Como orientação provisória de estudo, prever a análise da 1.ª, 2.ª e 3.ª formas normais, sujeita à confirmação dos próximos apontamentos. Os passos seguintes são sugestões de planeamento, não uma transcrição da metodologia da professora:

- Identificar dependências funcionais e chaves candidatas.
- Verificar a existência de redundâncias desnecessárias.
- Justificar se cada relação respeita as formas normais estudadas.
- Documentar eventuais alterações e verificar se preservam a informação necessária.

Validar o modelo com situações fictícias, por exemplo, um cliente que realiza dois alugueres em datas distintas, um veículo que nunca foi alugado e uma tentativa de sobreposição de alugueres.

## 9. Fase 7 — Relatório e defesa

O relatório deverá explicar o problema, o âmbito, os requisitos, as regras de negócio, as entidades, o diagrama EA, o mapeamento, a normalização, as decisões, as limitações e as estimativas de trabalho.

Durante a defesa, o objetivo é conseguir explicar **por que razão** cada decisão foi tomada, e não apenas mostrar o diagrama final.

## 10. Organização sugerida do repositório

```text
t06-rent-a-car/
├── README.md
├── docs/
│   ├── requisitos.md
│   ├── regras-de-negocio.md
│   ├── entidades-e-atributos.md
│   ├── modelo-relacional.md
│   └── normalizacao.md
├── diagramas/
│   └── diagrama-ea.drawio
└── relatorio/
```

Esta estrutura é uma sugestão para trabalhar no VS Code e Git. O formato `.drawio` pressupõe a utilização de uma extensão compatível; pode ser substituído pelo formato escolhido nas aulas. Criar os restantes ficheiros à medida que forem necessários. Não publicar os PDF da professora num repositório público sem autorização.

## 11. Cronograma proposto

| Período | Objetivo | Esforço estimado |
| --- | --- | ---: |
| 14–20 dezembro de 2026 | Levantamento de requisitos e regras de negócio | 4 h |
| 21–27 dezembro de 2026 | Entidades, atributos, associações e diagrama EA | 5 h |
| 28 dezembro–3 janeiro | Mapeamento relacional, normalização e validação | 5 h |
| 4–8 janeiro de 2027 | Relatório e apresentação | 4 h |
| 9–10 janeiro de 2027 | Revisão e preparação da defesa | 2 h |
| 11 janeiro de 2027 | Entrega e apresentação | — |

Estimativa inicial: 20 horas de trabalho autónomo, sujeita a revisão. Apenas a data de entrega e apresentação é fixada pelo enunciado.

## 12. Lista de progresso

- [ ] Ler o enunciado e os materiais da professora.
- [ ] Criar o repositório Git e o README.
- [ ] Definir o âmbito e os requisitos funcionais.
- [ ] Definir e validar as regras de negócio.
- [ ] Identificar entidades, atributos, domínios e chaves.
- [ ] Identificar associações, atributos dos relacionamentos, grau, cardinalidade e participação.
- [ ] Construir e rever o diagrama EA.
- [ ] Mapear para o modelo relacional.
- [ ] Confirmar as regras de mapeamento e obter o material detalhado de normalização.
- [ ] Aplicar e justificar a normalização.
- [ ] Validar o modelo com exemplos fictícios.
- [ ] Elaborar o relatório e a apresentação.
- [ ] Preparar a defesa e entregar no Moodle.

## 13. Primeira tarefa prática

Criar o ficheiro `docs/requisitos.md` e escrever, pelas próprias palavras:

1. Uma descrição da empresa de aluguer de automóveis.
2. O problema que a base de dados pretende resolver.
3. O que deve ser possível fazer com a base de dados.
4. As primeiras regras de negócio e as perguntas que ainda precisam de resposta.

Modelo de arranque para o ficheiro `docs/requisitos.md`:

```markdown
# Levantamento de requisitos — T06

## 1. Descrição da empresa
[A descrever por mim]

## 2. Problema a resolver
[A descrever por mim]

## 3. Âmbito
[O que incluir e o que deixar fora do projeto]

## 4. Requisitos funcionais
- RF01 — ...

## 5. Regras de negócio
- RN01 — ...

## 6. Dúvidas e decisões por validar
- ...
```

Não avançar para o diagrama definitivo antes de validar estes pontos. Fazer commits pequenos ao longo do projeto, por exemplo:

```bash
git add README.md
git commit -m "docs: inicia planeamento do projeto T06"
```

Estes comandos pressupõem que o repositório Git já está inicializado e que o terminal está na pasta do projeto.

## 14. Referências

- Enunciado da UC — *Trabalho Prático 1*, páginas 1 e 2, tema T06.
- `0 - Apresentação(1).pdf` — páginas 2, 4–7 e 9: duração, objetivos, conteúdos e avaliação.
- `1- BD Introdução(1).pdf` — páginas 5, 10, 17, 20, 27–29 e 31–32: dados, redundância, SGBD, níveis de abstração, relações, exemplo ER e esquema.
- `2 - Modelo Relacional(1).pdf` — páginas 5–11 e 13–16: terminologia, chaves, representação e integridade.
- `3 - Diagrama ER.pdf` — páginas 3–13, 14–31, 32–37 e 39–42: entidades, atributos, relacionamentos, cardinalidade, participação, entidades fracas, sequência de projeto e exercícios.

As páginas referem-se à posição de cada página no PDF, não necessariamente à numeração impressa no slide. Os materiais detalhados de mapeamento e normalização ainda estão por confirmar.

---

**Nota:** este README é um guia inicial de desenvolvimento. Não é o relatório final nem uma solução já concluída. As propostas de âmbito, regras de negócio, organização e cronograma continuam abertas às decisões do autor. O modelo final deverá ser construído e justificado pelo próprio estudante, com base na matéria da UC.
