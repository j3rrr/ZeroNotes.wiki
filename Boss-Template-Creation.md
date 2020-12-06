In this example we will create a Boss Template for heroic Shriekwing, the first Boss in Castle Nathria.

Since this guide is created before the raid is actually released, all timings are very vague, taken from beta testing logs.

What we know about the fight:
* The encounter has 2 Phases
* Phase 1 will last ~110 seconds
* Phase 2 will last ~40 seconds
* In Phase 1, the boss will cast "Earsplitting Shreak" twice and we want to assign healing cooldowns for this

Since Phase 2 is mostly run and survive, there are no specific casts that we would want to cover. That makes the fight relatively easy and clear.

We start with creating a new Template:
![](https://i.imgur.com/sLGvaFe.jpeg)

Now we create Phase 1, using the bottom left + button. We know, the phase will last about 110 seconds, so we set that time in the "Duration" Column.
![](https://i.imgur.com/WwUcup5.jpeg)

After that, we use the top left + button to create a new spell and assign it to Phase 1. Enter the Spell-ID and the first time it will occur, which is at ~40 seconds into the phase. Since it will be cast twice per phase, we set "X Times" to 2 and the interval again to 40 seconds. Lastly, we decide what kind of cooldowns and how many we want to assign to each cast. 
In this case for example, we want to use 2 healing cooldowns and thats it. If you want to assign some utility, like Anti Magic Zone etc, just set "Util" to something else. 
Also, we want the raid to stack in one place, so we can use stationary cooldowns.
![](https://i.imgur.com/aaN0sr0.jpeg)

I won't go into detail here, but if you want to further specify the cooldowns assigned, use the "Edit" button.

We now basically have everything we need for Phase 1. This is how the preview looks like:
![](https://i.imgur.com/luTes2B.jpeg)

Phase 2 or the Intermission does not really have anything to cover, so it would be enough to just setup a new Phase Divider (bottom left) and set the duration to 40 seconds and that's it. 
The boss will cast "Blood Shroud" at the beginning of phase 2, so you could add that spell, but since we don't want our note to be overpopulated, we dont really need it.

Phase 2 without any spell:

![](https://i.imgur.com/QYhTSyT.jpg)
![](https://i.imgur.com/EJyLKke.jpg)

Phase 2 with "Blood Shroud":

![](https://i.imgur.com/pQdKPpx.jpeg)

Now, all we have to do, is create more Phase Dividers, and setup the order and phases to use:
![](https://i.imgur.com/Pb4eYl3.jpg)

Which will result in:

![](https://i.imgur.com/E1KNN2G.jpeg)

And that's basically it. You can now use this template with a premade group template or using the live group feature.  
**Remember, that all timings are very very vague, so you may have to go back and adjust them if the encounter is different when you play it.**

To give you an idea of another way to setup the template, you could leave out Phase 2 completely  and use "Blood Shroud" as indicator for P2 and only repeat P1 multiple times, which would look something like this:  
![](https://i.imgur.com/i06gb9q.jpg)  
![](https://i.imgur.com/jYHQfOc.jpeg)

Just play around with it until you have everything setup.

Good luck in Castle Nathria!