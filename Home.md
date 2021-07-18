## Gauzarbeit Wiki

Here, you will find info on how to create new content as well as how to incorporate it into the main game.

## Documentation

### Globals 

`table Gauzarbeit.Event`
>This is a table that holds all the different types of Events. 

The types of Events are:

* Enter 
* Greet
* Ask
* Do
* Move
* Inspect
* Kill

`void Gauzarbeit.Spawn(number x, number y, string t_name)`
`void Gauzarbeit.Spawn(room r, string t_name)`
>Spawns a Thing with name `t_name` in the room either specified by the coordinates x and y or passed in.

---

### Thing 

#### Methods

`string Thing:getName()`
>Returns the name of the Thing.

`void Thing:broadcastMessage(string msg)`
>Sends a string to everyone in the room the Thing is in.

`void Thing:gainXP(number xp)`
>Add the specified ammount of xp to the Thing.

`void Thing:setMaxHealth(number hp)`
>Set the maximum health. This method also sets the Thing's current health to the specified ammount.

`number Thing:getLevel()`
>Returns the Thing's level.

`number Thing:getHP()`
>Returns the Thing's current health.

`void Thing:doSay(Thing target, string msg)`
>The Thing will say something to the target.

`void Thing:loseItem(Thing item)`
>Removes the specified item from the Thing's inventory

`void Thing:dropItem(Thing item)`
>Drops the specified item to the floor, adding it to the room the Thing is in.

`Thing Thing:getThing(string name)`
>Returns the Thing with the name specified that is in the current room. Returns nil otherwise.

`Thing Thing:getThing(string name)`
>Returns the Thing with the name specified that is in the Thing's current room. Returns nil otherwise.

`Thing Thing:getPlayer(string name)`
>Returns the Player with the name specified that is in the Thing's current room. Returns nil otherwise.

`void Thing:equipItem(Thing item)`
>The item is added to the Thing's equipment.

`void Thing:gainItem(string t_name)`
`void Thing:gainItem(Thing item)`
>Add the specified item or create a Thing with the specified name to the original Thing's inventory.



---

## Tutorials

### Creating New Things

Everything in Gauzarbeit, from a piece of equipment to an NPC is a **"Thing"**. This way, you have a unified way of creating new content. 
That means that you are never restricted with what your new item can do. You could have a chair that can also attack the player!

So, let's make a chair that will bite anyone that tries to sit on it.

`EvilChair.lua`

```lua
-- doInit runs when the Thing is created
function EvilChair:doInit() 
    self:setMaxHealth(20)
    self.setAttack(10)
end

-- onUse runs when someone interacts with the Thing. 
function EvilChair:onUse(user) 
    user:sendMessage("You try to sit on the chair...\n")
    self:doAttack(user)
    user:sendMessage("The chair goes back to sitting still...\n")
end

-- onInspect runs when a Player inspects the Thing. 
-- Returns a description of the Thign.
function EvilChair:onInspect(inspector)     
    return "You notice the chair moving slightly.\n"
end
```

### Creating New Rooms

A room is basically a square on the map grid. Inside it can be Players and Things. A room can either be an important landmark where important NPCs reside or just a regular part of the map like a forest area. 
Let's create a simple kitchen room.

`Kitchen.lua`

```lua
-- This function will run once when the Room is created.
function Kitchen:doInit()
    Gauzarbeit.Spawn(self, "WanderingCook") 
    
    -- Here, you could spawn other Things or 
    -- initialise neighbouring rooms.
end
```

`WanderingCook.lua`

```lua
-- This is in case we want to change the name of our "Thing" later.
Thing = WanderingCook 

-- This will run when a player talks to this NPC.
function Thing:onTalk(talker) 

    self:doSay(talker, "Looking to cook, eh?\n")

end
```

### Creating New Quests

Quests in Gauzarbeit are also Things, however they get a seperate section because they require some extra attention.

Let's create a quest that will require that our player kills 5 Rats and grab a piece of cheese from the floor.

**TODO**
