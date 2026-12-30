# T06 · Entidades e associações

[Diagramas em PDF](../diagramas/T06-EA.pdf) · [Relatório](../entrega/T06-Relatorio-EA.pdf)

## Entidades

### Cliente, pedido e contrato

**Cliente.** Pessoa que reserva ou assina o contrato. O nome completo, o endereço eletrónico e o telefone permitem tratar do pedido. Duas pessoas com o mesmo nome conservam identificadores diferentes.

**Reserva.** Pedido de uma categoria para um intervalo previsto. O estado permite distinguir uma reserva confirmada de uma reserva cancelada ou expirada.

**Aluguer.** Contrato com um titular e uma única viatura. Guarda a tarifa diária, o prazo de devolução e os instantes reais de levantamento e de devolução. A hora da assinatura pertence à associação *Assina*.

**Pagamento.** Tentativa de pagamento com montante, meio, estado e instante de registo. Uma tentativa recusada conserva o seu histórico sem diminuir a dívida.

### Frota e utilização

**Categoria de veículo.** Grupo comercial que reúne automóveis comparáveis. A designação Económico, por exemplo, permite confirmar um pedido antes de escolher um carro.

**Veículo.** Automóvel individual da frota. A matrícula é única. A marca, o modelo, a quilometragem inicial e o estado descrevem o veículo ao longo da sua vida na empresa.

**Manutenção.** Intervenção planeada ou realizada sobre uma viatura. O tipo, o estado e o período de intervenção permitem distinguir uma revisão prevista de uma reparação já concluída.

### Proteção e ocorrências

**Seguradora.** Empresa identificada pelo seu número e nome. Pode garantir uma cobertura ou receber uma comunicação de sinistro.

**Cobertura opcional.** Proteção disponível no catálogo. O nome, a descrição, o tipo, o preço diário de referência e a franquia de base descrevem a oferta comercial.

**Sinistro.** Ocorrência com instante, local, tipo e descrição. A estimativa de danos pode ainda ser desconhecida. Conta-se uma ocorrência por viatura alugada. Os danos no parque, fora do aluguer, ficam fora do âmbito.

## Associações

Os valores entre parênteses indicam o mínimo e o máximo, lidos junto de cada entidade.

### Efetua

**Cliente (0,N) · Reserva (1,1)**

Cada reserva tem um titular. Um cliente pode fazer várias reservas ao longo do tempo.

### Solicita

**Reserva (1,1) · Categoria de veículo (0,N)**

Cada pedido refere uma categoria. Uma categoria nova pode ainda não ter pedidos.

### Classifica

**Categoria de veículo (0,N) · Veículo (1,1)**

Cada veículo pertence a uma categoria. A empresa pode criar a categoria antes de receber as viaturas.

### Assina

**Cliente (0,N) · Aluguer (1,1)**

Cada contrato tem um titular. A associação regista o instante da assinatura.

### Dá origem a

**Reserva (0,1) · Aluguer (0,1)**

Uma reserva pode ficar sem contrato. Um contrato celebrado ao balcão pode dispensar a reserva. Quando existe conversão, cada parte intervém uma única vez.

### Utiliza

**Aluguer (1,1) · Veículo (0,N)**

Cada aluguer utiliza uma única viatura. A mesma viatura pode ainda não ter sido alugada ou já ter servido vários contratos em períodos diferentes.

### É submetido a

**Veículo (0,N) · Manutenção (1,1)**

Cada intervenção diz respeito a uma viatura. Uma viatura nova pode não ter histórico de oficina.

### Tem

**Aluguer (0,N) · Pagamento (1,1)**

Cada tentativa de pagamento refere um contrato. Este pode estar por pagar ou ter várias parcelas.

### Regista

**Aluguer (0,N) · Sinistro (1,1)**

Um aluguer pode decorrer sem incidentes ou registar vários. Cada sinistro pertence a um único aluguer, que identifica a viatura envolvida.

### Notifica

**Sinistro (0,N) · Seguradora (0,N)**

Um sinistro pode ser comunicado a várias seguradoras. Cada comunicação tem data e hora, estado e um número de processo quando disponível.

### Subscreve

**Aluguer (0,N) · Cobertura opcional (0,N) · Seguradora (0,N)**

Esta associação ternária reúne o contrato, a proteção escolhida e a empresa que a assegura. Regista o momento da adesão, o prémio e a franquia acordados.

No mesmo contrato, cada cobertura opcional só pode ser garantida por uma seguradora. Esta restrição complementa os três pares (0,N).
