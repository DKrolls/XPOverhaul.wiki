## Transaction commands
Nothing sucks more than earning over 30 levels of experience and then dying before having a chance to enchant it. One of the main ideas behind XPOverhaul is the ability to store experience such that it will persist after player death, completely eliminating the possibility of one losing their hard-earned XP. Transaction commands allow players to deposit, withdraw XP from a personal account as well as transfer it from one account to another.
### About command parameters
On this page and others, command parameters are specified using square brackets '\[ \]' and parentheses '( )'. Square brackets denote required fields and parentheses denote optional fields. For example, the \[amount\] field of /xpdeposit is required while the (L) is not.
***
### /xpdeposit \[amount\](L)
/xpdeposit will deposit a certain number of raw XP points (or alternatively levels) to one's personal XPOverhaul account. Including an upper- or lower-case 'L' immediately following the value in the \[amount\] field will allow players to deposit a specific number of levels (relative to their current experience level). For example, the command /xpd 5L when the player is at exactly 7 XP levels (91 XP) will deposit enough XP to bring the player to exactly 2 levels (16 XP). Therefore, their balance will increase by 75 XP. Alternatively, a player can perform /xpd all to deposit all their currently-held XP. This stored experience can later be withdrawn using /xpwithdraw. A convenient alias for /xpdeposit is /xpd.

![xpdeposit](http://imgur.com/WDnG0G4.png)
### /xpwithdraw \[amount\](L)
/xpwithdraw will withdraw a certain number of raw XP points (or alternatively levels) from one's personal XPOverhaul account. Including an upper- or lower-case 'L' immediately following the value in the \[amount\] field will allow players to withdraw a specific number of levels (relative to their current experience level). For example, the command /xpd 5L when the player is at exactly 2 XP levels (16 XP) will withdraw enough XP to bring the player to exactly 7 levels (91 XP). Therefore, their balance will decrease by 75 XP. Alternatively, a player can perform /xpw all to withdraw all their currently-held XP. This stored experience can be obtained using /xpdeposit. A convenient alias for /xpwithdraw is /xpw.

![xpwithdraw](http://i.imgur.com/AMeuig0.png)
### /xpbalance (account)
/xpbalance will display a user's total stored experience in raw XP point format. The optional (account) field will allow a player with permission to view a different account's balance. A convenient alias for /xpbalance is /xpb.

![xpbalance](http://i.imgur.com/S0nj6jP.png)
### /xpsend (source) \[destination\] \[amount\](L)
/xpsend will send a certain number of raw XP points (or alternatively levels) from a source account to a destination account. Running /xpsend with only the destination argument will use the sender's XP balance as the source account. Only players with special permission are able to specify an alternative source account. Including an upper- or lower-case 'L' immediately following the value in the \[amount\] field will allow players to send a specific number of levels (relative to their current experience level).For example, the command /xps Smileyguy19131 500 will send 500 XP points from the sender's account to Smileyguy19131. /xps Smileyguy19131 OtherAccount 1000 will send 1000 XP points from Smileyguy19131's account to OtherAccount's balance. Using this command will alert the source and destination accounts of the transaction if successful. This stored experience can be accessed using /xpwithdraw. A convenient alias for /xpsend is /xps.

![xpsend](http://i.imgur.com/P6KkuuJ.png)

### /xptop
/xptop will display the top XP balances achieved by players on the server, ranked from greatest to least as of the last time the plugin configuration files were loaded. The number of accounts to show is configurable by server administrators in the plugin's config.yml file.

![xptop](http://i.imgur.com/V7LxBlD.png)