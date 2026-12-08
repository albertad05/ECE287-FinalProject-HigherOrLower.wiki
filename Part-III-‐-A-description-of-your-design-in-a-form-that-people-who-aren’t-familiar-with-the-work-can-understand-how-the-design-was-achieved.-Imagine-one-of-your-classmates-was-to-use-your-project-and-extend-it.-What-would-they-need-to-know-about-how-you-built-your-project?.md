## Design

Various design elements have been implemented within our Higher or Lower design so as to enable the game to function properly. These include: a finite state machine, card memory, pseudorandom number generator, comparison feature, score keeping and a game over detection function.

## Card Memory

Card memory contains a virtual pack of cards (52 cards in total – 13 of each suit). Each card has an assigned rank and suit which enables the system to recognize the correct card.

Whilst the rank of a card is used to assess if a player has successfully predicted the card, the card’s suit is used for recognition. Card memory is therefore employed to both store and structure card data.

## Pseudorandom Number Generator

As previously mentioned, a pseudorandom number generator is included in our design in order to help shuffle the cards. If this were not performed, the cards would always be dealt out in the same sequence, resulting in the game becoming highly predictable. 

A 6-bit Linear Feedback Shift Register (LFSR) is used to produce pseudorandom numbers which represent card memory locations. On pressing of the start button, a seed value is produced by a continuously running 50MHz clock. This enables the seed to differ between different games. Only memory locations 0-51 are accepted.

The addresses are then utilized within the FSM to exchange cards and prevent both duplicate and missing cards. After one-thousand shuffles, there has therefore been fifty-two-thousand card exchanges and the game can then begin.

By using a time dependent seed value and multiple shuffles, it is hoped that card order will be further randomized and highly unpredictable. Cards are then accessed one at a time from memory when the game has begun.

# NOTE: When the reset button is pressed, that's when the constant seed 1D is chosen.

## Finite State Machine

A finite state machine is used to manage which stage of the game is currently being played. Although various design elements exist, these do not all function simultaneously. Instead, stages in the game are grouped together and managed by the FSM.

Initially, the game exists in an idle state. Following this, the game moves on to relevant phases including; shuffling, card dealing, processing player inputs, comparing cards and score keeping. Finally, following the fulfillment of the game over criterion, the system transitions into a game over state.

Utilizing a finite state machine proved to simplify the coding process and helped to manage when particular processes should occur.

## Comparison and Scoring

As a player gives their prediction, the system analyses the rank of the card that has just been dealt and compares it with the rank of the last card. Again, a case statement is implemented to analyze the different prediction choices and decide if the player’s prediction was accurate.

Should a player successfully predict a card, they will then receive points in accordance with the scoring criteria. Throughout the game, the system monitors individual scores so that a winner can be identified at the end.

## Game Over Detection

Upon entering the game over state, the system analyses each player’s score. Should one achieve a greater score than the other, they are recognized as being the winning player. If both players attain identical scores then the game ends in a draw.

## Reset

Players can reset the game and so play additional games, without needing to reprogrammed the board. Upon being pressed, the reset button causes the game to return to its original state, resets relevant game data and sets up the card pack for reshuffling.

## Future Development

By dividing our game into sections, the design has been structured in such a way that it can easily be understood and altered by another person. Further development may involve enabling more players to participate, introducing further game types and/or varying the duration of the game. In addition, enhancements could also be made to the display. Relevant areas of the design could be adjusted and the finite state machine adapted where appropriate in order to implement these developments.