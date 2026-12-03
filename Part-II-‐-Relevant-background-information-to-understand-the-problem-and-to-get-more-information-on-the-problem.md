## Background Information

The Higher or Lower guessing game requires you to guess if a card will be either higher or lower in value than the card already displayed. A standard pack of cards is employed (consisting of 4 suits, and 13 values within each suit). Within our project, only the card value is significant in deciding if a player has successfully guessed if a card will be higher or lower. The suit is simply to recognize what card is being referred to.

We are using Verilog (a hardware description language), alongside a DE1-SoC FPGA development board. This includes input and output components such as switches, buttons, LEDs and one seven segment LED display.

Finite state machines are widely and effectively utilized within various projects. Simply, a FSM is a device which can be in one of a limited number of states at any given time and has the ability to transition between these states based on current inputs and current state.

Memory is also a key area of our project, and is utilized in order to hold information regarding cards. In addition, our project includes the creation of a pseudo random number generator. This is used to enable a card deck to be shuffled. As digital hardware is deterministic in nature, a pseudorandom number generator is required to generate seemingly random numbers.

By integrating all of these areas, it becomes possible to electronically emulate a traditional card game, rather than using standard computer software.