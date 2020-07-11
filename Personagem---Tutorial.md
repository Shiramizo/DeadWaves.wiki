Para voltar a tela principal de personagem [clique aqui](https://github.com/Shiramizo/DeadWaves/wiki/Personagem)

***

Essa página é dedicada para um Passo A Passo de como criar um personagem do zero utilizando scripts que já existem.
Para mais informações sobre cada script, a lista de todos os scripts relevantes se encontram na página principal de [Personagem](https://github.com/Shiramizo/DeadWaves/wiki/Personagem).
Ela será atualizada conforme novos elementos de personagem são adicionados.

***
## 1- Criação básica
Primeiramente um objeto deve ser criado na scene, não esquecer de renomeá-lo.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial00.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial01.PNG)

Para facilitar a visualização, criarei um objeto filho do objeto Personagem e o chamarei de _Sprite_. Ele irá conter o **Sprite Renderer** que é a visualização do personagem. Por razões de exemplo vou escolher um spritesheet de testes do megaman como base, e usarei o megaman_7 como o sprite inicial.

_Extra: Após isso eu alterei a cor do sprite para Amarelo para não confundir com o outro megaman que já existia na cena_

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial02.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial03.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial04.PNG)

Criarei mais um objeto, chamado Collider, e colocarei um colisor no personagem. Escolhi um **Capsule Collider 2D** e vou configurá-lo para ficar da forma que eu escolher ser a melhor para o sprite.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial05.PNG)

## 2- Comportamento e controle
Para conter as informações relevantes ao personagem, preciso criar um **Character Info** _(Create/Character/Information)_ com o nome do meu Personagem. Também vou deixá-lo configurado com as informações necessárias.

_PS: Essas informações podem ser alteradas a qualquer momento, principalmente durante testes e balanceamento, elas foram configuradas assim justamente por esse motivo!_

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial06.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial07.PNG)

Agora é hora de decidir qual o comportamento do personagem e adicionar um **Character Behaviour** nele. Existem várias possibilidades de Character Behaviour, mas a que existe atualmente é a do Kid, então irei adicionar o **Kid Behaviour** no meu objeto Personagem.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial08.PNG)

Note que, ao adicionar o Kid Behaviour, automaticamente foram adicionados mais dois componentes: **Character Info Container** e **Character Control**.
Eles são usados em conjunto, e como dependem entre si, o próprio código faz o tratamento de adicionar quem falta. A hierarquia é a seguinte: _Character Behaviour necessita de um Character Control que necessita de um Character Info Container._

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial09.PNG)

Vou arrastar o meu **PersonagemInfo** para o espaço **Info** de **Character Info Container**, dessa forma estou formalizando que as informações de meu PersonagemInfo vão ser usadas no meu objeto Personagem. Note que a descrição do personagem no código de behaviour foi atualizada também.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial10.PNG)

O Character Control possui uma váriavel Contact Debug que vai ser retirada no futuro, está lá apenas por questões de testes.

Configurei o Kid Behaviour de acordo com os parâmetros fornecidos e como eu desejo que o personagem se comporte. Ignorei a variável de debug. O personagem não possui Animator, então criei um no mesmo objeto. Não é necessário associar as variáveis Animator e Jump Manager pois o código de Kid já procura automaticamente no play mode.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial11.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial12.PNG)

Aproveitando que estou no objeto Personagem, vou adicionar o componente **Seeker**, que faz parte do sistema de **Pathfinding** que o projeto está usando atualmente. Como o Kid é um NPC que se movimenta, o Seeker deve ser um código adicionado automaticamente, isso já foi corrigido para próximas versões.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial13.PNG)

Da mesma forma que o item anterior, um **Rigidbody** deve ser adicionado para qualquer objeto que se movimenta com física. Nesse caso, já foi corrigido para todo Character Control adicionar um **Rigidbody2D** no personagem, mas atualmente vou adicionar na mão. 

Não esqueça de configurá-lo de acordo com seus gostos e objetivos, esse é um dos componentes que mais fazem a diferença no assunto simulação de física do Unity, uma mudança de material ou de drag pode alterar completamente como o personagem se comporta, sem ter que mexer em outras variáveis mais diretas (exemplo, aumentar o drag pode ser a melhor opção para fazer um personagem que se movimenta lento ao invés de ficar diminuindo a curva de velocidade no seu scriptable Info). Como estamos numa fase 2D, o Rigidbody2D deve ser usado. Se em algum momento isso mudar e o projeto tiver que rodar em 3D, então o Rigidbody deve ser apenas **Rigidbody**.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial21.PNG)

## 3- Detecção de chão

Seguindo para o objeto collider, criarei dois objetos que são servirão como **sensores de chão**. Um é para chão logo abaixo do personagem e outro será para chão na diagonal, para detectar rampa. Chamarei um de **GroundSensor** e outro de **SlopeSensor**.

Para configurar o objeto como um sensor, basta adicionar um componente **Raycast Sensor** e configurá-lo da forma que preferir. Recomendo que os sensores sejam configurados baseados no colisor. Como cada sensor é um objeto separado, também, podem ser facilmente movidos.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial14.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial15.PNG)

No objeto pai dos sensores, no meu caso, o objeto Collider, colocarei um componente do tipo **Ground Manager** que irá lidar com os sensores de chão e também fazer a comunicação com o Character Control. O Ground Manager possui uma mensagem sobre prioridade, isso quer dizer, para a detecção de chão e de direção de movimento, o código usa o colisor com **maior prioridade** para fazer seus cálculos, ou seja, quem está primeiro na ordem. No meu caso, o detector de chão reto está acima do detector de chão de rampa, se eu quiser mudar a prioridade, basta **arrastar** o detector de rampa para uma posição **acima** do detector de chão reto.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial16.PNG) ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial17.PNG)

## 4- Pulo (NPC)

O Kid é um personagem que tem possibilidade de pulo, logo, mais um componente é necessário. Criarei um objeto chamado de Jump Manager, que, da mesma forma que o Ground Manager, será um gerenciador de sensores que, ao detectar algo, diz ao personagem que é possível pular. Ele vai possuir um código **Jump Manager** (ou seja, nomeei o objeto com o mesmo nome do componente que ele tem).

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial18.PNG)

Da mesma forma com o Ground Manager, basta adicionar Raycast Sensors e configurá-los. Simples assim.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial19.PNG)

## Finalização

Finalmente, temos um personagem que funciona, para ser manipulado da forma que desejar.

> ![](https://github.com/Shiramizo/DeadWaves/blob/master/OutrosMateriais/Wiki/Personagem/Tutorial20.PNG)
