## FAQ
Please read through this document before asking questions about the plugin.

### Q: I have the XP, bottle and lapis. Why can I not create a Bottle O' Enchanting?
A: The enchantment requires an _empty_ glass bottle. If you still can't enchant, check that you have the permission XPO.bottle and that "allow-bottle-enchanting" is true in the plugin config.yml.

### Q: What does the (L) mean at the end of some commands?
A: The 'L' stands for "levels." Should the user wish to deposit/withdraw a certain number of levels rather than raw XP points, they can suffix the \[amount\] parameter with an 'L' to denote levels ie: /xpw 30L. The L is case-insensitive and is not preceded by a space.
Minecraft's XP leveling is nonlinear, meaning as you collect more XP, it gets harder and harder to level up. This means running /xpd 5L at 5 levels of experience will deposit 5 XP while /xpd 5L at 30 experience levels will deposit 485. When withdrawing XP levels, it will always withdraw enough to where your ending level will equal the starting level plus the number of levels withdrawn. When sending XP from one account to another or granting it through /xpm, all levels are normalized to zero.

### Q: I just deposited 5 levels and now it says I don't have enough XP to withdraw the same 5 levels!
A: Did you earn any XP between then and now? See the preceding question. The 5 XP levels between 25 and 30 are worth _way_ more than those between 0 and 5. 

### Q: How do I deduct XP from a player's account?
A: The /xpmodify command works with negative values as well. /xpm Player -50 will deduct 50 XP points from Player's account.

### Q: How do I get the plugin to accept changes I've made to the config.yml?
A: Restart the server or run [/xpr.](https://github.com/DKrolls/XPOverhaul/wiki/Administrator-commands#xpreload)

### Q: I found a bug! What do I do?
A: Please report it in the [Issue Tracker.](https://github.com/DKrolls/XPOverhaul/issues)