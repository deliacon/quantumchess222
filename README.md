Project: QUANTUM CHESS
Team: 035
Members: Brody Curtis, Tim Chen, Aneesh Movva, Delia Connelly

We recreated the game of chess fully in JavaScript.  It has all the same functionalities of chess, with one key difference: our game gives the user the ability to use quantum superposition on their pieces.  We took inspiration from the Schrodinger's Cat experiment.  In the experiment there is a cat in a box with poison.  The cat either eats the poison and dies or doesn't.  While the box is closed, no one can see whether the cat ate the poison or not, so it is BOTH dead and alive.  It is not until the box gets open that the result is revealed.  This is our attempt to put that into chess.

To use superposition on a piece, a player must devote a turn to "split" a piece into a fake and real part.  Then whenever they like, that person may move the split piece into a location for the fake piece and a separate location for the real piece.  The opponent sees two pieces and sees that they are split, but they cannot see which one is real or fake.  When the opponent captures one of the pieces, then it is revealed whether that piece was real or not.

Aside from the superposition, the rest of the game is played like normal chess.  The only modification we made to the rules of chess is the fact that there are no checks or checkmates, in order to win the king must be captured.  This eliminates the possibility of a player being able to solve which piece is real or fake by analyzing which of their king moves would be legal.  So we made it so you have to capture the king to win.

To play the game simply open the "index.html" file in google and play.  A game is played on one device, and that device is physically passed between players for each to move.

There are a few limitations to note.  We did not code certain chess functionalities like pawn promotion or en passant because they were much harder than anticipated to code.  There also is no playing accross devices for the same reason.

Everyone in the group had the same roles during coding.  We would all meet at our weekly meetings, discuss what made sense for us to code next, and who wanted to do what.  Then we would split the coding responsibilities, code on our own throughout the week, and meet back up next week to review each other's code.  During that meeting we would review for bugs and altar whatever was needed so that they meshed together properly.  After we felt that all the code from that week was proper, we would all commit our individual codes then speak about what needed to be done for the upcoming week.  We repeated this process with almost no friction throughout the semester.