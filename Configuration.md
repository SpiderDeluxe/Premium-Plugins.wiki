# Configuration

The folder contains two very important files, the first is the settings file that manages all functionalities and the second is the message file that is contained in the localisation folder

## settings.yml 
This is the main configuration file. You can control all settings within this file, and it will automatically be updated when you install a newer version of this plugin.

``Comments with # are removed when the file is updated. This is managed by Bukkit and nothing I can do about.``


This file is constantly being updated and improved, this page will probably not be updated from the current version, but it is of understanding

```

# !-------------------------------------------------------------------------------------------------!
#                       Welcome to the main configuration of ClaimsProtection
#                           Created by SpiderDeluxe for *NameServer*
# !-------------------------------------------------------------------------------------------------!

# -------------------------------------------------------------------------------------------
# Here you can set the main config of the plugin
# -------------------------------------------------------------------------------------------
Claims:
  #
  # These settings are used to determine the size of the region of a claim, the area that will be protected.
  #
  Region:
    Small:
      Width: 15
      Length: 15
      Height: 200
    Medium:
      Width: 30
      Length: 30
      Height: 200
    Big:
      Width: 50
      Length: 50
      Height: 200
# -------------------------------------------------------------------------------------------
# Here you can set the raid configuration
# -------------------------------------------------------------------------------------------
Raid:
  #
  # Duration of a siege
  #
  Time_Of_Siege: 20 minutes
  #
  # It is the number of deaths of the defenders that are needed for the claim to be won
  #
  Kill_To_Win_Siege: 10
  #
  # Time of protection from last siege
  #
  Time_Protection_From_Siege: 1 day
  #
  #
  #
  Max_Siege_For_Day: 3
# -------------------------------------------------------------------------------------------
# Here you can set the economy configuration
# -------------------------------------------------------------------------------------------
Economy:
  #
  # Purchase price of claim slot
  Claim_Price: 100
  #
  # Purchase price of claim block
  Buy_CB_Price: 2
  #
  # Selling price of claim block
  Sell_CB_Earning: 1
  #
  # Allows players to earn Cliam locks by playing on the server
  Playing_CB_Earning:
    #
    # If is true every time played a player earn a claim
    Is_Enabled: true
    #
    # How often does it send claimBlcoks to the playing player
    Time: 1 minute
    #
    # How many claims does it give you each time
    Amount: 10
# -------------------------------------------------------------------------------------------
# Here you can set the all commands related config
# -------------------------------------------------------------------------------------------
Commands:
  #
  # Manage Claim
  #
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
  #
  # Manage Claim's Member
  #
  Member:
    Add:
      Name: "add_member"
      Description: "Use this command to add permission to a player"
      Permission: "claims.members"
    Remove:
      Name: "remove_member"
      Description: "Use this command to remove permission to a player"
      Permission: "claims.members"
  #
  # Manage ClaimBlocks
  #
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
  #
  # Siege
  #
  Siege:
    Name: "siege"
    Description: "Use this command to siege a claim."
    Permission: "claims.siege"
  #
  # See Border of Claims
  #
  See_Border:
    Name: "map"
    Description: "Use this command to see the claims around you"
    Permission: "claims.map"
# -------------------------------------------------------------------------------------------
# Here you can set all the notification internal to plugin
# -------------------------------------------------------------------------------------------
# Placeholders list:
# -- Claim's info --
# {player} -> playerName
# {claim_name} -> the name of this claim
# {claim_size} -> info about claim's size
# {claim_coords} -> the coords of the claim
# {claim_owner} -> the claim's owner
# {claim_members} -> amount of claim members
Notification:
  #
  # Message sent when the player enters a claim
  #
  Enter_Claim:
    # Type of message sent when the player enters a claim
    # Available values: Toast, ActionBar, Title, Only_Title
    #
    Type: Toast
    #
    # Title sent when the player enters a claim
    # placeholders--> {claim_coords} {claim_owner}
    #
    Title: '&c&lWelcome to Claim &f{claim_coords}'
    #
    # Subtitle sent when the player enters a claim
    # Only compatible with type: "Title"
    #
    SubTitle: '&4Under the Control of &f{claim_owner}'
    #
    # Enter the item that is to appear on the toast notification, then the name of the item.
    # Only compatible with type: "Toast"
    #
    Toast_Icon: FEATHER
    #
    # Sound you hear as you enter the claim
    #
    Sound: LEVEL_UP 1.0 2.0

# -------------------------------------------------------------------------------------------
# Here you can edit all the menu in the plugin
# -------------------------------------------------------------------------------------------
# Placeholders list:
# -- Claim's info --
# {player} -> playerName
# {claim_name} -> the name of this claim
# {claim_size} -> info about claim's size
# {claim_coords} -> the coords of the claim
# {claim_owner} -> the claim's owner
# {claim_members} -> amount of claim members
Menu:
  #
  # Buttons for the claim management menu, where you can see information and do various actions
  Claim_Panel:
    Info_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:front_player_head"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "{#7e8490}&l{claim_coords}"
        Material: "IRON_BLOCK"
        Lores:
          - "{#7e8490}Leader: &f{claim_owner}"
          - "{#7e8490}Size: &f{claim_size}"
          - "{#7e8490}Members: &f{claim_members}"
    Settings_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "claims:settings_icon"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "&f&lSettings"
        Material: "IRON_BLOCK"
        Lores:
          - "&7AT THE TIME NO SETTINGS FOR CLAIMS"
    Members_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "claims:team_icon"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "&f&lSettings"
        Material: "IRON_BLOCK"
        Lores:
          - "&7Click to see the list of members of claim."
    Abandon_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:empty_icon"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "&f&lAbandon"
        Material: "IRON_BLOCK"
        Lores:
          - "&7Click to unclaim."
  #
  # Menu buttons to see all your claims, where you can choose which one to display
  Claim_List:
    Elements_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none")
      Item_Adder:
        ID: "none"
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "{#7e8490}&l{claim_name}"
        Material: "IRON_BLOCK"
        Lores:
          - "{#7e8490}Leader: &f{claim_owner}"
          - "{#7e8490}Size: &f{claim_size}"
          - "{#7e8490}Members: &f{claim_members}"
  #
  #  Buttons for the menu to find a player among those online to add to the claim and
  #  buttons in the permit selection for the chosen player
  # Placeholder -> {member_name} -> name of member; {first_join} -> first join the server
  Player_Permission:
    Elements_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:front_player_head"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "{#7e8490}&l{member_name}"
        Material: "IRON_BLOCK"
        Lores:
          - "{#7e8490}Permission: &f"
          - "{#7e8490}Click Left -> set player as trusted."
          - "{#7e8490}Click Right -> set player as access."
  #
  # All buttons in the menu for the list of players associated with the claim and the menu for managing an individual player of the claim
  Member_List:
    # Placeholder -> {member_name} -> name of member; {member_permission} -> permissionType name; {first_join} -> first join the server
    Elements_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:front_player_head"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "{#7e8490}&l{member_name}"
        Material: "IRON_BLOCK"
        Lores:
          - "{#7e8490}Permission: &f{member_permission}"
          - "{#7e8490}First Join: &f{first_join}"
          - ""
          - "{#7e8490}Click left to open his member panel."
    Trusted_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:empty_icon"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "&f&lTrusted"
        Material: "IRON_BLOCK"
        Lores:
          -  "&7Click to set this member as trust member"
          -  "(It can do everything into the claim)."
    Access_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:empty_icon"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "&f&lAccess"
        Material: "IRON_BLOCK"
        Lores:
          - "&7Click to set this member as access member"
          - "(It can interact into the claim)."
    Kick_Button:
      #
      # Check if is a ItemAdder Item (Must be different from "none") or/and choose to override name/lore
      Item_Adder:
        ID: "stardust:empty_icon"
        Override_Name: true
        Override_Lore: true
      #
      # Classic Item configuration
      # The plugin will use this if ItemAdder's Item is none or will take only name/lore is ovveride
      #
      Item:
        Name: "&f&lKick"
        Material: "IRON_BLOCK"
        Lores:
          - "&7Click to kick player"
  #
  #
  #
  Textures:
    #
    #
    Empty_Icon: "claims:empty_icon"
    #
    #


#
# The command names to execute the main plugin command
#
Command_Aliases: [ claims, claim ]
Prefix: "&8[&eClaims&8] &7"
Log_Lag_Over_Milis: 100
Debug: [ ]
Version: 1

```
