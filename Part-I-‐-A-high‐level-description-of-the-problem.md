## The Creation of Higher or Lower (High-Low)

The goal of our project was to design and implement a two player Higher or Lower card game using Verilog and the DE1-SoC FPGA board. The objective of the game is for players to correctly predict whether the next card drawn from a standard fifty-two card deck will have a higher or lower rank than the current card drawn. Players earn points based on their predictions, and the player with the highest score at the end of the game wins.

The main challenge of this project was recreating a traditional card game entirely through digital hardware. This required developing a system capable of storing and shuffling cards, identifying their ranks and suits, tracking player scores, processing user inputs, and determining the winner.

To accomplish this, our design incorporates a FSM (finite state machine), memory, and a pseudorandom number generator. These components work together to create an interactive card game that can be played and restarted directly on the board.