# Device
This project is using a basic 4x4 keypad (a membrane keypad). It takes 8 GPIO connections to make it fully functional.

## Device Picture & Pin Out
<img width="246" height="520" alt="image" src="https://github.com/user-attachments/assets/0e85b9d6-6928-4b7e-8c9e-d00be75e4378" />

## RPI Pin Out Connections
<img width="1500" height="800" alt="image" src="https://github.com/user-attachments/assets/ac5aefcb-be01-4314-8e3b-03ffec2203f2" />

The way that this 4x4 keypad matrix driver works is, I connect all columns to an ISR handler, set all rows high, and when one button is pressed, an interrupt is triggered and hops over to the ISR handler. The ISR handler simply disables the other column interrupts from triggering, then queues the reading of the other pins to a work queue which runs at the task level, not interrupt level. So the point of the ISR handler is to just schedule other work to be done.

That additional work will set the rows to low, then set one row to low at a time, and then read each column looking for which one is toggled, this is how you find which button was actually pressed.

When the button is found, all rows are set back to high, the columns interrupts are enabled, and the work is done.

I found that you must know which pins are pulled up or down in order to set active high or low in the device tree for the GPIO's. Also, maintaining all GPIO's which are pulled up or pulled down for all the columns then all of the rows is important or else the logic of the keypad will not function.