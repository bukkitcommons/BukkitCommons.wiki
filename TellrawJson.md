This class can create TellrawJson by Chains.

## Create a tellraw with hover show item and click to run command
```Java
TellrawJson.create().text("[Preview Item]").hoverItem(new ItemStack(Material.BEDROCK)).clickCommand("/qs preview").setBold().send(Bukkit.getPlayer("Ghost_chu"));
```

## Link two TellrawJson to one TellrawJson
```Java
TellrawJson tjsonA = TellrawJson.create().text("Deep").color(ChatColor.BLACK);
TellrawJson tjsonB = TellrawJson.create().text("Deep").color(ChatColor.BLACK);
TellrawJson tjsonC = TellrawJson.create().text("♂").color(ChatColor.WHITE);
TellrawJson tjsonD = TellrawJson.create().text("Dark").color(ChatColor.YELLOW);

TellrawJson tjsonFinal = tjsonA.link(tjsonB.link(tjsonc.link(jsonD)));
tjsonFinal.send(Bukkit.getPlayer("Ghost_chu"));
```
And you can see in game: `DeepDeep♂Dark` in game with colors

## More
There only a example, you can use this to make own you magic tellraw!

