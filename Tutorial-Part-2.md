Okay, so this is just gonna explain how the script is structured, so that you can add your own parts of it.

Effectively, at line 50 and beyond in [the script](https://github.com/RepeatGitHub/Tools-Altered-for-Combatibility/blob/main/tac.js) is devoted to changes to modded tools. As explained in the script itself, you are able to tell which mod's tools are being edited by the "if (Platform.isModLoaded('mod_id')) {" part above the section of the script you are looking at, closed by a line saying "}".

Let's give the example of adding combatibility to a theoretical mod named "Cool Emerald Tools" with the namespace "coolemeraldtools".> 
In your script (of which is inside your fork of this project), insert the following code right under the line with "Modded Tools" on it. (Line 82)
> if (Platform.isModLoaded('coolemeraldtools')) {

> // Pickaxes

> 

> // Shovels

> 

> // Hoes

> 

> }

This is the way I structure each individual mod's combatibility changes, however you can structure it however you want. (For the sake of the tutorial, I will be referencing this structure.)

Now, this is where the real fun begins.
Using the example of the Cool Emerald Tools mod, look at the values of the Emerald Sword and Emerald Axe added by this mod. (In the example, the Emerald Sword has 9 Attack Damage and 1.6 Attack Speed, and the Emerald Axe has 11 Attack Damage and 1 Attack Speed.) Then, referencing the changes to Pickaxe/Shovel/Hoe Attack Damage/Speed from this mod, you can probably calculate what each of the Attack Damage/Speed values for each of the Emerald tools should be set to. Be sure to put this in some chart for future reference.

Once that's done, time to actually change the values according to your calculations.
For Attack Damage and Attack Speed, paste this code in its respective section of your if statement.

> event.modify('!!!ITEMIDHERE', item => {

>   item.tier.tierOptions.attackDamageBonus = !!!DAMAGEHERE

>   item.tier.tierOptions.speed = !!!SPEEDHERE

> })

(Replace the !!!ITEMIDHERE with your item id in the format "modid:item", which you can find the ID of any item ingame by doing F3+H to enable advanced tooltips, and hovering over the item in your inventory. For damage, replace !!!DAMAGEHERE with the damage you want the tool to deal, minus one. If you wanted something to have 5 Attack Damage, put 4.0, since the damage is adding to your fist damage, which is 1.0. For speed, replace !!!SPEEDHERE with the speed you want the tool to have, minus 4. (It's completely normal for this number to go into the negatives.) If you wanted something to have 1.2 Attack Speed, put -2.8, since the attack speed is adding to (or subtracting from) your fist's base attack speed, which is 4.0.)

And voila, you're done!