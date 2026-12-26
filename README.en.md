<h1 align="center">Two buttons and an LED</h1>

<p align="center">An ESP32 exercise in state retention and input order.</p>

<p align="center"><a href="README.md">Português</a> &nbsp;·&nbsp; <a href="sketch_mar24a.ino">Open sketch</a> &nbsp;·&nbsp; <a href="#state-table">State table</a> &nbsp;·&nbsp; <a href="Captura%20de%20tela%202026-03-24%20080726.png">Circuit</a></p>

<p align="center"><code>ESP32</code> &nbsp; <code>Arduino</code> &nbsp; <code>GPIO 5 / 4 / 2</code></p>

## What if both buttons are pressed?

The LED ends that loop off. GPIO 5 is read first and requests on. GPIO 4 is read second and requests off. The two independent `if` statements allow the second write to take effect.

![Sample 03 retains the previous LED state. At sample 04 both inputs are high and the LED ends low.](assets/gpio.svg)

Sample **03** holds the previous LED state. Sample **04** ends with the LED off. The columns represent successive loop iterations, which may have different durations.

## State table

| GPIO 5 · on | GPIO 4 · off | GPIO 2 LED at the end of the loop |
| --- | --- | --- |
| 0 | 0 | Previous state |
| 1 | 0 | On |
| 0 | 1 | Off |
| 1 | 1 | Off |

The program waits 200 ms after switching the LED off. This also happens while the off button is held. The delay does not provide full switch debouncing.

The sketch compiled for ESP32 Dev Module on Arduino-ESP32 2.0.17. All eight simulated cases passed, covering the four input pairs with the LED initially on and initially off.

## Check the example

The illustration is a study record. Verify the wiring before use. An external LED needs a suitable series resistor. Both inputs use `INPUT` and need a defined level when released. The table assumes active-high buttons.

Open the sketch in the Arduino IDE. If prompted, let the IDE create a matching local folder. Select the board and port and verify the sketch. Check each button separately, release both and compare the result with the table. If both are pressed, release order can affect later cycles.

The table describes the software logic. Physical measurements are still pending.

<details>
<summary>View the circuit illustration</summary>

![Original ESP32 circuit illustration](Captura%20de%20tela%202026-03-24%20080726.png)

</details>

---

<p align="center"><a href="https://github.com/ViniciusCavassani">Vinicius Cavassani</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/Projects/blob/main/README.en.md">MQ-2 analog readings</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/esp32-led-control/issues/new">Open an issue</a></p>
