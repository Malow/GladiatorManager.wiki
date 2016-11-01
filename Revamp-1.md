```
AccountServer - Login, Register, Forgot PW, Reset PW

GladiatorServer
Database table Player - id, fk_acc_id, username (from acc), rating, current_match_id, is_searching_for_game
Database table Matches - id, fk_player1_id, fk_player2_id, username1, username2, rating1, rating2, status, winner, rating_change
GetMyInfo(authToken) -> Verify authToken, Return username, rating, current_match_id, is_searching_for_game
GetMatchHistory(username) -> Return list of matches with status finished
QueueMatchmaking -> returns true if player has no current_match_id, adds player to MatchmakingHandler (singleton)
LeaveQueue -> returns true if game was not found in time.

Gladiator RubyOnRails-portal flow
Login etc. -> AccountServer, save authToken
GetMyInfo -> GladiatorServer
    if current_match_id show popup for joining ongoing match. 
    if is_searching_for_game then show pop up saying you are in queue and a button to leave.
3 tabs.
    My Info, shows match history, my rating and username, my rank.
    Leaderboard, shows leaderboard.
    Play Match, shows a Queue button. Shows a "Test unity-client" button.
Auto-refresh via javascript everywhere that does GetMyInfo each 3 seconds. Updates the info and shows popup for match.
Match-popup button to launch Unity Client. Sends in matchId and authToken to Unity.

MatchmakingHandler
AddToQueue(player_id)
RemoveFromQueue(player_id)
When 2 players are matched create a GladiatorGameServerInstance and send them there.


GladitorGameServerInstance
Create GladitorGameServerInstance From MatchmakingHandler with arguments: 2x Mercenary list, one for each player, authTokens for each player. Register instance with SocketListener.
Handles setting stats after game.

GladiatorSocketListener
When a player connects and sends a match-i, add the client (with socket) to that match. match checks authTokens of request.


http://answers.unity3d.com/questions/490404/how-do-i-launch-my-unity-game-from-a-url-in-androi.html
https://forum.unity3d.com/threads/how-to-call-an-android-ios-unity-app-from-a-website.140429/
```