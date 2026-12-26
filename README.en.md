# Two-button LED control on ESP32

[Português](README.md) · [Arduino sketch](sketch_mar24a.ino)

One button switches an LED on and another switches it off. What happens if both inputs read high? The sketch checks the on button first, then the off button. The last write determines the output.

| GPIO 5 · on | GPIO 4 · off | GPIO 2 LED at the end of the loop |
| --- | --- | --- |
| 0 | 0 | Previous state |
| 1 | 0 | On |
| 0 | 1 | Off |
| 1 | 1 | Off |

The program waits 200 ms after switching the LED off. This also happens while the off button is held. The delay does not provide full switch debouncing.

![Original ESP32 circuit illustration](Captura%20de%20tela%202026-03-24%20080726.png)

## Check the example

The illustration is a study record. Verify the wiring before use. An external LED needs a suitable series resistor. Both inputs use `INPUT` and need a defined level when released. The table assumes active-high buttons.

Open the sketch in the Arduino IDE. If prompted, let the IDE create a matching local folder. Select the board and port and verify the sketch. Check each button separately, release both and compare the result with the table. If both are pressed, release order can affect later cycles.

The table describes the software logic. Physical measurements are still pending.
