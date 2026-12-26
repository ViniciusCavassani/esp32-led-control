<h1 align="center">Dois botões e um LED</h1>

<p align="center">Um exercício com ESP32 sobre memória de estado e ordem de leitura.</p>

<p align="center"><a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="sketch_mar24a.ino">Abrir sketch</a> &nbsp;·&nbsp; <a href="#tabela-de-estados">Tabela de estados</a> &nbsp;·&nbsp; <a href="Captura%20de%20tela%202026-03-24%20080726.png">Circuito</a></p>

<p align="center"><code>ESP32</code> &nbsp; <code>Arduino</code> &nbsp; <code>GPIO 5 / 4 / 2</code></p>

## E se os dois botões forem pressionados juntos?

O LED termina o ciclo apagado. O programa lê o GPIO 5 e manda ligar. Em seguida, lê o GPIO 4 e manda desligar. Como são dois `if` independentes, a segunda escrita prevalece se ambas as entradas forem altas.

![Na leitura 03 o LED continua ligado. Na leitura 04 os dois botões valem 1 e o LED termina apagado.](assets/gpio.svg)

Nos seis ciclos ilustrados, o LED conserva o estado no **03** e desliga no **04**. As colunas indicam leituras sucessivas. A duração real dos ciclos varia.

## Tabela de estados

| GPIO 5 · ligar | GPIO 4 · desligar | LED no fim do ciclo |
| --- | --- | --- |
| 0 | 0 | Mantém o estado anterior |
| 1 | 0 | Aceso |
| 0 | 1 | Apagado |
| 1 | 1 | Apagado |

Os valores representam níveis lógicos lidos pelo programa. O LED está associado ao GPIO 2. O sketch usa dois testes independentes e aguarda 200 ms depois de desligar o LED. Essa pausa também ocorre se o botão de desligar permanecer pressionado. Ela não trata integralmente o ruído dos botões.

## Verificação

O sketch compilou para ESP32 Dev Module com Arduino-ESP32 2.0.17. A simulação percorreu os quatro pares de entradas, uma vez com o LED inicialmente apagado e outra com ele aceso. **8 de 8 casos** coincidiram com a tabela.

## Conferir o comportamento

1. Abra [sketch_mar24a.ino](sketch_mar24a.ino) na Arduino IDE. Se a IDE pedir uma pasta com o mesmo nome do sketch, aceite criá-la na cópia local.
2. Selecione a placa e a porta, confira o circuito e verifique a compilação antes de enviar.
3. Pressione apenas o botão de ligar e solte. Verifique se o LED permanece aceso.
4. Pressione os dois botões, solte e observe o estado final. Considere a ordem de soltura ao interpretar o resultado.
5. Teste o botão de desligar isoladamente e compare com a tabela.

Leituras de bancada e medições de ruído ainda não estão documentadas.

<details>
<summary>Ver a imagem do circuito e as premissas de ligação</summary>

![Imagem original da placa ESP32 com dois botões e um LED](Captura%20de%20tela%202026-03-24%20080726.png)

A imagem registra o estudo inicial. Confira as ligações antes de reproduzir o circuito. O LED externo precisa de um resistor em série adequado. Como os botões estão configurados em `INPUT`, cada entrada deve ter um nível definido também quando estiver solta. A tabela presume 0 em repouso e 1 quando pressionado.

</details>

---

<p align="center"><a href="https://github.com/ViniciusCavassani">Vinicius Cavassani</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/Projects">Leituras analógicas com MQ-2</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/esp32-led-control/issues/new">Abrir issue</a></p>
