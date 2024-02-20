# Commands
To use commands, simply execute them via the console or the in-game chat. Many commands support additional parameters, see below.

[] = optional arguments (use only one at once, or one + reason when muting or clearing the chat)
<> = required arguments
TIP: The short variant for /claims is /claim.

## Edit

In the section on permissions I elaborate on the command customisation system, it can be useful as it increases customisation

In addition to the individual command names, it is also possible to change the command name, these changes obviously require a restart of the server and not just the plugin.

```Command_Aliases: [ claims, claim ] ```

***
# Claim Manage Commands

All command sections consider the name of the default command, obviously the arguments do not change and are the same regardless of the name chosen for the command

## Create a Claim
* Command: “/claim create”
* Description: Create your own claim, warn you if you cannot
## Delete your Claim
* Command: “/claim delete”
* Description: Eliminate the claim where you are
## Expand your Claim 
* Command: “/claim expand [size]
* Description: Expand the claim where you are looking in the direction you want to expand it
## Retract your Claim
* Command: “/claim retract [size] 
* Description: Retract the claim where you are looking in the direction where you want to reduce it
## List of Claim
* Command: “/claim list”
* Description: It opens a gui showing the claims you have and clicking on it opens the menu with all your claims

# Claim’s Members Commands
## Add a member to your claim
* Command: “/claim add_member [name] [ACCESS|TRUSTED]
* Description: Add a player to your claim so they can interact with it
## Remove a member from your claim
* Command: “/claim remove_member [name]”
* Description: Remove a player who is part of your claim


# ClaimBlocks Commands
## Buy claimblocks
* Command: “/claim buycb [amount]”
* Description: Buy new claimblocks to be able to claim or enlarge your claim
## Sell claimblocks
* Command: “/claim sellcb [amount]”
* Description: Sell your claimblocks by earning in-game currency
## See your claimblocks
* Command: “/claim seecb”
* Description: See how many claims you have
## Watch progress to earn claimblocks
* Command: “/claim earncb“
* Description: See how far you have to go to earn more claimBlocks

# Misc Commands
## Start Siege
* Command: “/claim siege”
* Description: If you are inside an enemy claim the siege begins
## See border of claims
* Command: “/claim map”
* Description: See all claim boundaries near you for 5 seconds