## Permissions reference
This is a quick reference of permissions. See [Transaction commands](https://github.com/DKrolls/XPOverhaul/wiki/Transaction-commands) or [Administrator commands](https://github.com/DKrolls/XPOverhaul/wiki/Administrator-commands) for more detailed documentation.
### Player commands

| Player Command               | Permission          | Aliases | Description                                  | 
| --------------               | ------------------- | ------- | -------------------------------------------- |
| /xpdeposit \[amount\](L)     | XPO.transaction     | /xpd    | Deposits \[amount\] to the sender's personal account. |
| /xpwithdraw \[amount\](L)    | XPO.transaction     | /xpw | Withdraws \[amount\] from the sender's personal account.
| /xpbalance     | XPO.transaction     | /xpb | Displays the sender's balance. |
| /xpbalance (account)    | XPO.transaction.other     | /xpb | Displays the (account)'s balance. |
| /xpsend \[destination\] \[amount\](L) | XPO.send | /xps | Transfers \[amount\] XP from the sender's personal account to that of \[destination\]. |
| /xpsend (source) \[destination\] \[amount\](L) | XPO.send.other | /xps | Transfers \[amount\] XP from the (source)'s personal account to that of \[destination\]. |
| /xptop | XPO.transaction.top | /xpt | Allows viewing top XP balances. |

### Administrator commands
| Administrator Command | Permission | Aliases | Description |
| --------------------- | ------------- | --- | --- |
| /xpreload             | XPO.admin     | /xpr | Reloads configuration files and updates /xptop listing. |
| /xpmodify \[account\] \[amount\](L)   | XPO.admin     | /xpm | Changes the given account by the given amount. Negative amounts will subtract XP from the specified account. |

### Miscellaneous permissions
| Permission | Description |
| --- | --- |
| XPO.bottle | Allows a player to enchant glass bottles to receive bottles o' enchanting. |