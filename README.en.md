<h1 align="center">Two-button LED control</h1>

<p align="center">🟢 <strong>Completed project</strong></p>

I programmed an ESP32 to control an LED with separate on and off buttons. A single press changes the light, and the LED keeps its state after the button is released.

<p align="center"><code>ESP32</code> &nbsp; <code>Arduino</code> &nbsp; <code>C++</code> &nbsp; <code>GPIO</code></p>

<p align="center"><a href="README.md">Português</a> &nbsp;·&nbsp; <a href="sketch_mar24a.ino">Code</a> &nbsp;·&nbsp; <a href="Captura%20de%20tela%202026-03-24%20080726.png">Circuit</a> &nbsp;·&nbsp; <a href="#state-table">States</a></p>

## How it works

GPIO 5 turns the LED on and GPIO 4 turns it off. The program checks the on button first, so the off command wins if both inputs are high in the same cycle.

![Sample 03 retains the previous LED state. At sample 04 both inputs are high and the LED ends low.](assets/gpio.svg)

In sample **03**, both buttons are released and the light stays on. In **04**, both inputs are high and the light turns off. Each column represents one pass through the loop.

## Results and lessons

All **eight simulated cases** matched the expected LED state. I tested the four button combinations with the LED initially on and off. This exercise showed how the order of instructions sets command priority.

## State table

| GPIO 5 · on | GPIO 4 · off | GPIO 2 LED at the end of the loop |
| --- | --- | --- |
| 0 | 0 | Previous state |
| 1 | 0 | On |
| 0 | 1 | Off |
| 1 | 1 | Off |

The program waits 200 ms after switching the LED off. This also happens while the off button is held. The delay does not provide full switch debouncing.

## Technical documentation

The sketch compiled for ESP32 Dev Module with Arduino-ESP32 2.0.17.

<details>
<summary>View circuit and setup guide</summary>

![Original ESP32 circuit illustration](Captura%20de%20tela%202026-03-24%20080726.png)

The illustration is a study record. Verify the wiring before use. An external LED needs a suitable series resistor. Both inputs use `INPUT` and need a defined level when released. The table assumes active-high buttons.

Open the sketch in the Arduino IDE. If prompted, let the IDE create a matching local folder. Select the board and port and verify the sketch. Check each button separately, release both and compare the result with the table. If both are pressed, release order can affect later cycles.

</details>
