Class Player:

vars : name, cards, game, held, otherplayer

Methods : hold, hit, takeAction, eval_hand, is_bust, reset

Class Game:

vars : player1, player2, deck, records

Methods: MakeNewGame, setPlayern, setDefaultPlayer, start, next_move, evaluate_winner, update_winner, draw, introduce(Make players aware of each 
other), GameEnd

Method Start : self.introduce(), self.nextmove()

Method GameEnd: evaluate winner and update records

if deck is empty put in a new deck.

reset both players

Method next_move: if deck is empty, GameEnd()

if both player held, GameEnd()

if either player is bust, GameEnd()

if player 1 held, swap player 1 and 2

player1.takeAction()

swap player1 and player 2

next_move()