# Controle de LED com ESP32 e dois botões

[English](README.en.md) · [Sketch](sketch_mar24a.ino) · [Imagem do circuito](Captura%20de%20tela%202026-03-24%20080726.png)

Neste exercício, um botão liga o LED e outro o desliga. O que acontece se os dois forem pressionados juntos? O ESP32 lê o comando de ligar primeiro e o de desligar em seguida. Se ambas as leituras forem altas no mesmo ciclo, a segunda escrita prevalece.

## Tabela de estados

| GPIO 5 · ligar | GPIO 4 · desligar | LED no fim do ciclo |
| --- | --- | --- |
| 0 | 0 | Mantém o estado anterior |
| 1 | 0 | Aceso |
| 0 | 1 | Apagado |
| 1 | 1 | Apagado |

Os valores representam níveis lógicos lidos pelo programa. O LED está associado ao GPIO 2. O sketch usa dois testes independentes e aguarda 200 ms depois de desligar o LED. Essa pausa também ocorre se o botão de desligar permanecer pressionado. Ela não trata integralmente o ruído dos botões.

## Registro do circuito

![Imagem original da placa ESP32 com dois botões e um LED](Captura%20de%20tela%202026-03-24%20080726.png)

A imagem registra o estudo inicial. Confira as ligações antes de reproduzir o circuito. O LED externo precisa de um resistor em série adequado. Como os botões estão configurados em `INPUT`, cada entrada deve ter um nível definido também quando estiver solta. A tabela presume 0 em repouso e 1 quando pressionado.

## Conferir o comportamento

1. Abra [sketch_mar24a.ino](sketch_mar24a.ino) na Arduino IDE. Se a IDE pedir uma pasta com o mesmo nome do sketch, aceite criá-la na cópia local.
2. Selecione a placa e a porta, confira o circuito e verifique a compilação antes de enviar.
3. Pressione apenas o botão de ligar e solte. Verifique se o LED permanece aceso.
4. Pressione os dois botões, solte e observe o estado final. Considere a ordem de soltura ao interpretar o resultado.
5. Teste o botão de desligar isoladamente e compare com a tabela.

A tabela foi deduzida do código. Leituras de bancada e medições de ruído ainda não estão documentadas.
