Our microcontroller can measure electrical voltages and turn them into a number.  This is done by an _Analog To Digital Converter_ (_ADC_).  Some microcontrollers can convert a dozen voltages at once but ours can only measure one.  The pin on our NodeMCU board that has an ADC is labeled `A0`.

We'll use an electronic device that can produce a variable voltage for us to measure.  The device is called a _potentiometer_ ('pot' for short).  Here is an electrical _schema_ (also known as a _circuit diagram_) for the circuit we're going to build.

![Don't update during club time](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/potentiometer-a0_schem.png)

Here's what it would look like on a _breadboard_.

![Don't update during club time](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/potentiometer-a0_bb.png)
