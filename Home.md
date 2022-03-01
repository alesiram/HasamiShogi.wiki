# Welcome to the Hasami Shogi Game wiki!

## Below you will find program details. 

The program contains one class, HasamiShogiGame. The programs classes and method description is below. 

``Class HasamiShogiGame:
	“““A simulator for playing an abstract board game, Hasami 						
          Shogi”””
	def __init__(self):
	“““Initializes any data members, does not take any 							                parameters.”””
		pass

	def get_game_state(self):
		“““No parameter requirement, returns 'UNFINISHED', 							  'RED_WON' or‘BLACK_WON’.”””
		pass

	def get_active_player(self):
		“““No parameter requirement, returns whose turn it is 						- either 'RED' or 'BLACK'.”””
				pass

		def get_num_captured_pieces(self, player_captured):
		“““One parameter requirement, either RED' or 'BLACK', 						and returns the number of pieces of that color 								that have been captured.”””
				pass

		def make_move(self, start_pos, end_pos):
		“““Two parameter requirement, strings that represent ``							the square moved from and the square moved to. 								For example, make_move('b3', 'b9'). If the square 							being moved from does not contain a piece 								belonging to the player whose turn it is, or if 							the indicated move is not legal, or if the game 							has already been won, then it should just return 							False. Otherwise it should make the indicated 								move, remove any captured pieces, update the game 							state if necessary, update whose turn it is, and 							return True.”””
				pass

		def get_square_occupant(self):
		“““One parameter requirement, a string representing a 						square (such as 'i7'), and returns 'RED', 								'BLACK', or 'NONE', depending on whether the 								specified square is occupied by a red piece, a 								black piece, or neither.”””
				pass


	

DETAILED TEXT DESCRIPTIONS OF HOW TO HANDLE THE SCENARIOS
Determining how to store the board: The board will be stored in the Class HasamiShogiGame as a list of lists.
Initializing the board: The board will be initialized in the Class HasamiShogiGame.The list of lists will have R and B strings in locations where players are currently located based on moves made. At the start the board will have Bs on the lower part of the board and Rs on the upper part of the board.
Determining how to track which player's turn it is to play right now:A variable will store which player has the current move. Starting with black, the variable will update when current player has completed their move
Determining how to validate piece movement:Check if the move is only on x axis or only on y axis. Also check if the new location is not already taken. And that the move does not move piece outside the board. 
Determining when pieces have been captured: A piece is captured using the custodian method which is when a player occupies the two cells adjacent to their piece either horizontally or vertically. An enemy is a corner cell can be captured by occupying two cells that orthogonally surround it. 
	Note: Captured pieces are removed form the game, multiple pieces can be captured 	in a single move if all the cells between the capturing players two pieces are 			filled by the enemy men. 

	When a play is made. We will check if there are any of the opposite player 				pieces sandwiched between the current players pieces on the x or y axis. 
	If R completes a move, check if there are any Bs stuck vertically or 						horizontally between the just moved R pieces and any other R piece.
	If B completes a move, check if there are any Rs stuck vertically or 						horizontally between the just moved B pieces and any other B piece.
Determining when the game has ended: The game will end when one player captures all but one of their opponents men. After every move, remove any captured pieces from the board and check if there is only one of the opponents pieces left.  We will only check this case for the player ( color ) who did not make the last move. 