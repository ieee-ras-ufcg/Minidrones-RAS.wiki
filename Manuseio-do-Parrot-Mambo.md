# Introdução 
Esse trabalho tem como finalidade entender como estabelecer uma interconexão com o minidrone **Parrot Mambo** por meio dos softwares **MATLAB** e o **SimuLink** para conseguir modelar, simular e implementar diferentes algoritmos para embarcar no minidrone. A priori, o Mambo assim como o modelo DJI Tello são classificados como minidrones, uma vez que possuem tamanho reduzido e custo relativamente baixo, o que é ideal para aplicações educacionais. A abordagem que será utilizada nesse documento leva em consideração o nível mínimo de entendimento sobre os drones, mas é necessário a compreensão de sua modelagem física. Caso o leitor não possua esses conceitos, esse _[Vídeo](https://www.youtube.com/watch?v=hGcGPUqB67Q&t=1s)_ é ideal para iniciar a compreensão. 

# Especificações do Parrot Mambo
!(Parrot Mambo)[https://github.com/ieee-ras-ufcg/Minidrones-RAS/blob/c68ef431627d7c9310ce775d05500868b87fcc99/Imagens/Mambo.jpg]
Antes de entender como controlar e modelar o minidrone, é necessário copreeender quais são suas especificações técnicas para entender quais recursos pode-se utilizar durante os futuros objetivos. Primeiramente, o _[Guia para o Parrot Mambo](https://www.parrot.com/assets/s3fs-public/2021-09/mambo_quick-start-guide_uk-fr-sp-de-it-nl-pt-ar_0.pdf)_ é importante para auxiliar a compreensão da disposição espacial dos componentes e oferece um guia rápido para a utilização do drone. Então, abaixo está um pequeno resumos de suas especificações.
* **Sensores de Estabilização:** Unidade de Medição Inercial (IMU) para avaliar velocidade, inclinação e contato com obstáculos (acelerômetro e giroscópio de 3 eixos).
* **Energia:** Bateria LiPo de 550 mAh 9 minutos de autonomia sem acessório nem protetores de hélice. Além disso, 30 minutos de tempo de carga com carregador de 2,1A.
* **Conectividade Parrot:** Sistema patenteado para conectar acessórios remotos ao drone.
* **Dimensões:** 18x18cm com protetores de hélice.
* **Estabilização Vertical:** Sensor ultrassônico (4m de altitude no modo quad). Ademais, o drone possui um sensor de pressão.
* **Design Aeronáutico:** Software de estabilização e controle de voo com relação otimizada entre peso e velocidade.
* **Alcance do Bluetooth:** 20m com smartphone e 100m com Parrot Flypad.
* **Compatibilidade com Sistemas Operacionais:** IOS 7 ou superior / Android 4.3 ou superior.
* **Estabilização Horizontal:** Sensor de câmera.
* **Medição de Velocidade (MODO QUAD):** Câmera vertical de 60 FPS.
* **Peso:** 63 g (sem protetores ou acessórios).
* **SDK:** Sistema operacional Linux. SDK disponível em _[Parrot.com](https://www.parrot.com/en)_.

# FreeFlight Mini
A primeira atividade que deve-se realizar quando estiver iniciando o uso de minidrones é aprender como controlar eles da maneira mais fácil possível para uma atividade lúdica e instigante. Para isso, é necessário instalar o aplicativo **FreeFlight Mini** para poder controlar o drone via bluetooth e realizar os comandos pelo próprio celular. Nesse aplicativo, é possível realizar a movimentação do VANT, capturar fotos com a câmera do minidrone, fazer manobras, entre outras funcionalidades. Esse processo pode ser evidenciado em _[Parrot Minidrones - MAMBO - Tutorial #3: Tips & Tricks](https://www.youtube.com/watch?v=49d7OvWrJMc)_.
