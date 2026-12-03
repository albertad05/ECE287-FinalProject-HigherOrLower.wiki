## Results and Testing

Our project successfully produced a Higher or Lower card game for two players, which has been created using Verilog code and the DE1-SoC FPGA. The system is able to randomize a set of 52 cards, and show the value and suit of a card. Players can then guess the value of the next card, and the system can analyze these guesses. Scores can be monitored and a winner can be identified.

Being able to both save and randomize cards was a key section of our design. This enabled us to digitally emulate a physical pack of cards.

Our system also had a 2-player scoring function. If a player guesses a card value correctly, their score is increased and they are able to continue guessing. However, if a guess is incorrect then it becomes the opposing player’s turn. Finally, the two player scores are analyzed to establish the overall winner.

It was also key that we provided players with a method to alternate between seeing the present card, and seeing both of their scores. This functionality was achieved through the use of a push button on the FPGA.

Following compilation of our design in Quartus, we discovered that under 1% of the adaptive logic and memory on the FPGA was used. Thus there is still considerable potential to further enhance and develop our design in the future.

Our design synthesized and fitted well in Quartus. Additional hardware testing and appropriate timing analysis will then be required to thoroughly confirm both the operation and dependability of our system.