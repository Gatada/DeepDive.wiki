An AI driven agent that uses the camera on your smart phone to recognise the positions of the chess board, allowing the player to use a real world chess board to play online chess.

The app using the agent will connect the player to popular backends like [Lichess.com](https://lichess.org) and [Chess.com](https://www.chess.com), and use voice to communicate the moves of the opponent.

# Outline

We would likely need to train multiple models (probably a [CNN](https://en.wikipedia.org/wiki/Convolutional_neural_network) to figure out the pieces on a board.

There is also position recognition.

Peter has suggested to start by writing a random 3D chess board training data generator, with literally 100,000s of small images. It may be worth searching https://huggingface.co/ to see if there are any prebuilt models.

<img width="467" alt="Image Classification and Object Detection" src="https://github.com/Gatada/DeepDive/assets/326334/981f507f-d6e9-4a90-ac91-9bc73e7bd43e">

## Needed Networks
1. Position Neural Network (PNN): analyses the board layout in the image and returns a set of occupied squares {G1, F2, G3, G4, ... }.  It would also return a set of coordinates (top left corner, bottom right corner) in the image space for each piece.
2. Pieces Recognition Neural Network:  Feeding in the image section for each piece, the network would identify the piece based on the image section. This NN would need to be trained to deal with occluded pieces. 

To avoid total occlusion of chess pieces, the PNN would be able to provide a confidence level based on the angle of the board. When the confidence level drops too low, the board cannot be assessed correctly. The player setting up the device to use the agent should be warned prior to starting the game.