Notes

Host -> Start game
* Request 
  * 
* Return
  * GameID

Players -> Join Game Lobby
* Request
  * PlayerID
  * Name

Host -> Start Game

Pre-Game
* Assign Roles
* Set Player Order
* Select Quest Leader
* Send appropriate information to players. Begin quests

Quest
* Leader Sends Quest Proposal
* Players Vote on Proposal
* Branch -> Back to step 1 or continue depending on vote
* Players on quest are accepted
* Players approve or deny request
* Quest is approved/denied and stored in state
* Next Quest

Has good won enough rounds? If yes, ask assassin for their vote.
Has a winner been determined? If yes end, If not move go to next quest.


