# Permissions
We recommend using LuckPerms as a permissions plugin, as it has proven its stability over the years.

***

We strongly advise against being an operator on a production server, as you are very likely to run into problems like the one above, not only with our plugins, but also with many others that automatically give any bypass permissions if you are an operator.

One of the best features of ClaimsProtection is that you can see the required permissions directly in the error message when you try to execute a command to which you do not have access. There are very few initial permissions, but you can customise them all from the settings.

***
## /claims command

All these commands are part of the Commands section of the settings, as you can see you can change the command description and name as well as the required permission.

Some of these changes (command names) require a restart of the server. If you need a more in-depth look at how these commands work, check out the section in the wiki

### Claim Manage 
```  
  Claims:
    Create:
      Name: "claim"
      Description: "Use this command to claim a territory."
      Permission: "claims.player"
    Delete:
      Name: "unclaim|delete"
      Description: "Use this command to unclaim."
      Permission: "claims.player"
    Expand:
      Name: "expand"
      Description: "Use this command to expand a claim."
      Permission: "claims.player"
    Retract:
      Name: "retract"
      Description: "Use this command to retract a claim."
      Permission: "claims.player"
    List:
      Name: "list"
      Description: "Use this command to see all your claims."
      Permission: "claims.player" 
```
### Claim’s Members Manage
```
  Member:
    Add:
      Name: "add_member"
      Description: "Use this command to add permission to a player"
      Permission: "claims.members"
    Remove:
      Name: "remove_member"
      Description: "Use this command to remove permission to a player"
      Permission: "claims.members"
```


### Manage ClaimBlocks
```
  Claim_Blocks:
    Buy:
      Name: "buyCB"
      Description: "Use this command to buy some claimblocks."
      Permission: "claims.claimblocks"
    Sell:
      Name: "sellCB"
      Description: "Use this command to sell some claimblocks."
      Permission: "claims.claimblocks"
    See:
      Name: "cb|claimblocks"
      Description: "Use this command to see how much claimblocks you have"
      Permission: "claims.claimblocks"
    Earn:
      Name: "earnCB"
      Description: "Use this command to track the time left to earn claimblocks."
      Permission: "claims.claimblocks"
```
### Misc Commands

```
  Siege:
    Name: "siege"
    Description: "Use this command to siege a claim."
    Permission: "claims.siege"
  See_Border:
    Name: "map"
    Description: "Use this command to see the claims around you"
    Permission: "claims.map
```