# T06 · Guião da apresentação do modelo E-A

O ensaio proposto dura cinco minutos. A divisão de falas é uma sugestão. As páginas indicadas pertencem ao relatório. O exemplo é fictício.

## 1 e 2 · Vasco · O problema da troca · 45 segundos

«Uma cliente aluga um Clio durante três dias. A meio da viagem, um impacto danifica o para-brisas e ela troca o Clio por um Peugeot. Que matrícula deve a empresa comunicar à seguradora?»

Mostra a sequência das 14h15, 14h30 e 15h00. O dano ocorreu 45 minutos antes da troca. Se o contrato guardasse apenas a última matrícula, quem fosse investigar veria o Peugeot.

## 3 · Filipe · O contrato e a viatura · 45 segundos

«Um contrato pode incluir várias atribuições. Uma atribuição é o período em que o cliente está com um determinado carro. Termina a primeira, começa a segunda e o contrato continua.»

Na página 8, aponta para **(1,N)** junto de Aluguer. Há pelo menos uma atribuição e pode haver várias. O **(1,1)** junto de Atribuição significa que cada período pertence a um único contrato. Se te perguntarem como sabes qual foi o carro, explica que o sinistro fica ligado à atribuição em vigor.

## 4 · Vasco · O zero no diagrama · 35 segundos

«Um cliente pode registar-se hoje e fazer a primeira reserva só amanhã. É por isso que escrevemos (0,N) junto de Cliente. No sentido inverso, toda a reserva tem exatamente um titular.»

Mostra o exemplo da página 2. Nesta variante de Chen, o par representa o mínimo e o máximo de participações da entidade ao lado.

## 5 · Filipe · As três partes do seguro · 45 segundos

«Para descrever o acordo, precisamos de responder a três perguntas. Qual é o contrato? Que proteção foi escolhida? Que empresa a assegura? No nosso exemplo, é o contrato 17, a cobertura de vidros e a Seguradora A.»

Mostra a página 9. Explica que a associação se chama ternária porque tem três participantes. A mesma cobertura pode ser assegurada por outra empresa noutro contrato. Para cada par de contrato e cobertura só se admite uma seguradora.

## 6 · Vasco · A reserva impossível · 35 segundos

«De manhã está livre o Peugeot. À tarde está livre o Clio. Qual dos dois podemos entregar à cliente das nove às dezoito?»

Espera pela resposta e explica a regra da página 11. Para aceitar a reserva, uma viatura precisa de estar disponível para o período completo. Uma substituição por avaria é uma exceção posterior.

## 7 · Filipe · Ocorrência e comunicação · 40 segundos

«O sinistro é o que aconteceu. A participação é a comunicação à seguradora. Se o vidro partiu às 14h15 e a comunicação só foi feita às 14h30, qual das horas identifica o veículo envolvido?»

A resposta é 14h15. Mesmo que a comunicação fosse posterior à troca, o carro continuaria a ser o Clio. Só se notificou a seguradora da cobertura afetada.

## 8 · Ambos · Conclusão · 55 segundos

**Vasco** explica as 30 horas com o Clio e as 42 com o Peugeot. Juntas, correspondem a três dias. Se cada período fosse arredondado separadamente, seriam cobrados quatro dias.

**Filipe** explica os 120 € da tarifa e os 12 € das coberturas. Dos três pagamentos tentados, só 50 € e 82 € foram recebidos. A tentativa recusada de 15 € não reduziu a dívida. A estimativa dos danos também não entra automaticamente na cobrança.

«A empresa consegue recuperar a matrícula correta, os 350 km percorridos e o valor dos três dias de aluguer, mesmo depois de uma troca de carro.»

## Perguntas para praticar

- **Porque pode uma reserva ficar sem contrato?** O cliente pode cancelar ou não comparecer.
- **Pode existir aluguer sem reserva?** Sim, quando o cliente celebra o contrato diretamente ao balcão.
- **Porque existe uma categoria?** A empresa compromete-se a entregar um tipo de viatura e escolhe a matrícula no levantamento.
- **Porque se guardam leituras de combustível e quilometragem em cada atribuição?** Cada carro tem o seu próprio depósito e conta-quilómetros.
- **Como se calculam os 350 km?** O Clio percorreu 42 146 menos 42 000, ou seja, 146 km. O Peugeot percorreu 18 504 menos 18 300, ou seja, 204 km.
- **É possível um sinistro às 15h00 pertencer à primeira atribuição?** Pela regra usada no projeto, a hora final fica excluída e a inicial fica incluída. Às 15h00 já vigora a segunda atribuição.
- **Porque se distingue o preço de referência do prémio acordado?** A oferta da empresa pode mudar sem alterar aquilo que ficou combinado com o cliente.
