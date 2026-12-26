<h1 align="center">Controle de LED com dois botões</h1>

<p align="center">🟢 <strong>Projeto concluído</strong></p>

Programei um ESP32 para ligar e desligar um LED com dois botões independentes. Um toque basta para mudar o estado da luz, que permanece acesa ou apagada depois que o botão é solto.

<p align="center"><code>ESP32</code> &nbsp; <code>Arduino</code> &nbsp; <code>C++</code> &nbsp; <code>GPIO</code></p>

<p align="center"><a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="sketch_mar24a.ino">Código</a> &nbsp;·&nbsp; <a href="Captura%20de%20tela%202026-03-24%20080726.png">Circuito</a> &nbsp;·&nbsp; <a href="#tabela-de-estados">Estados</a></p>

## Funcionamento

O GPIO 5 liga o LED e o GPIO 4 o desliga. O programa lê primeiro o botão de ligar. Se os dois estiverem pressionados no mesmo ciclo, a última instrução apaga o LED.

![Na leitura 03 o LED continua ligado. Na leitura 04 os dois botões valem 1 e o LED termina apagado.](assets/gpio.svg)

Na coluna **03**, nenhum botão está pressionado e a luz continua acesa. Na **04**, as duas entradas estão ativas e a luz se apaga. Cada coluna representa um ciclo do programa.

## Resultados e aprendizados

Os **oito casos simulados** confirmaram o estado final do LED. Testei as quatro combinações de botões com a luz inicialmente acesa e apagada. O exercício mostrou como a ordem das instruções define qual comando prevalece.

## Tabela de estados

| GPIO 5 · ligar | GPIO 4 · desligar | LED no fim do ciclo |
| --- | --- | --- |
| 0 | 0 | Mantém o estado anterior |
| 1 | 0 | Aceso |
| 0 | 1 | Apagado |
| 1 | 1 | Apagado |

Os valores representam níveis lógicos lidos pelo programa. O LED está associado ao GPIO 2. O sketch usa dois testes independentes e aguarda 200 ms depois de desligar o LED. Essa pausa também ocorre se o botão de desligar permanecer pressionado. Ela não trata integralmente o ruído dos botões.

## Documentação técnica

O programa compilou para ESP32 Dev Module com Arduino-ESP32 2.0.17.

<details>
<summary>Ver o circuito e o guia de montagem</summary>

![Imagem original da placa ESP32 com dois botões e um LED](Captura%20de%20tela%202026-03-24%20080726.png)

A imagem registra o estudo inicial. Confira as ligações antes de reproduzir o circuito. O LED externo precisa de um resistor em série adequado. Como os botões estão configurados em `INPUT`, cada entrada deve ter um nível definido também quando estiver solta. A tabela presume 0 em repouso e 1 quando pressionado.

1. Abra [sketch_mar24a.ino](sketch_mar24a.ino) na Arduino IDE. Se a IDE pedir uma pasta com o mesmo nome do sketch, aceite criá-la na cópia local.
2. Selecione a placa e a porta, confira o circuito e verifique a compilação antes de enviar.
3. Pressione apenas o botão de ligar e solte. Verifique se o LED permanece aceso.
4. Pressione os dois botões, solte e observe o estado final. Considere a ordem de soltura ao interpretar o resultado.
5. Teste o botão de desligar isoladamente e compare com a tabela.

</details>
