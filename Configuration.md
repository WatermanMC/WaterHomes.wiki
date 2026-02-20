# Configuration

### tp-delay
Bypass permission: `waterhomes.tpdelay.bypass`
This part you can manage the delay of /home teleportation.

### tp-cooldown
Bypass permission: `waterhomes.cooldown.bypass`
This part you can manage the cooldown, to prevent command spam.

### banned-words
Bypass permission: `waterhomes.bannedwords.bypass`<br>
You can list there banned words so players cannot set a home with that name.<br>
Regex pattern is allowed.

### home-group-imits
Permission: `waterhomes.sethome.<group>`<br>
You can limit players how many homes they can make.<br>
Example: You added "default" section, and set it 2 homes they can make. You should give a user/group a permission: `waterhomes.sethome.default` to take effect.<br>
**NOTE: This is not automatically assigned in your permissions manager. You have to do it.**

### unsafe-blocks
Bypass permission: `waterhomes.unsafeblocks.bypass`<br>
You can list banned blocks here (Please use PaperMC API Blocks) so players cannot set a home within that block<br>
Set home will fail if the plugin detected the unsafe blocks within 2 blocks radius of player