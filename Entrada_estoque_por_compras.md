# Fluxo: Entrada de produtos no estoque por compras

|Etapa|Módulo|Programa|Descrição|
|-----|------|--------|---------|
|01 |Estoque |[B15 - Solicitação de materiais](B15)|Havendo a necessidade de aquisição de novos materiais seja para o processo produtivo, ou para uma [ordem de manutenção](F04), é aberta uma solicitação de materiais|
|02 |Estoque |[B16 - Análise de solicitação de materiais](B16)|A solicitação é analisada, e são definidas: quantidade que deve ser consumida do estoque, quantidade que deve ser comprada e ainda a quantidade que deva ser adquirida para manter um estoque de reposição|
|03 |Compras |[G01 - Requisição de compra de materiais](G01)|Conforme definido na análise, são geradas as requisições de compras para atendimento da necessidade e para reposição|
|04 |Compras |[G11 - Aprovação da compra de materiais](G11)|As requisições de compras são aprovadas, passando para o status "aguardando emissão de OC".|
|05 |Compras |[G31 - Requisição de compra de materiais (relatório)](G31) / Siger|A partir do relatório [G31](G31), é realizada a emissão das ordens de compra no Siger.|
|06 |Compras |Integração|Periodicamente, é gerado um arquivo excel contendo as ordens de compra em aberto no Siger. Este arquivo é integrado pelo Bullcontrol, atualizando os dados das requisições de compras de materiais.|
|07 |Compras |[G13 - Agendamento de recebimento de materiais](G13)|Caso seja necessária uma logística mais complexa no recebimento, pode ser necessário agendar o recebimento do material, de forma que o recebimento não conflite com o despacho de alguma programação|
|08 |Compras |[C310 - Relatório de despachos programações e recebimentos de materiais](C310) / [G14 - Contato recebimento de materiais](G14)|Guiando-se pelo relatório [C310](C310), é acordada uma data para o recebimento das mercadorias. O contato é registrado no programa [G14](G14)|
|09 |Logística |[I10 - Apontamento de funcionário](I10)|Logística realiza o apontamento relativo ao recebimento dos materiais agendados|
|10 |Compras |[G15 - Efetivação de agendamento de materiais](G15)|Após o recebimento dos materiais, o agendamento deve ser efetivado para que deixe de ser exibido no programa [I10](I10) como agendamento pendente de recebimento|
|11 |Estoque |[B11 - Recebimento de materiais](B11)|A entrada no estoque acontece quando o material é recebido pelo programa B11. Dependendo do material, pode ser possível importar os dados de outros programas, como no caso de [tambores](B190) e [bobinas](B192)|

## Diagrama do fluxo

![image](https://user-images.githubusercontent.com/1282312/197876478-f7473549-2a04-4b04-82f3-f17c29acc850.png)


