​# Commands List 

## 1. Locomotion Class

​Actions that change the character's position or posture.

* Movement: Move to, Run from, Sneak, Crawl, Jump, Leap over, Swim, Squeeze through.

* Posture: Sit down, Stand up, Lay down, Crouch, Rest, Nap.

* State Control: Wait / Stay.

​## 2. Interaction Class

​Actions involving the physical manipulation of the environment or objects.
​
* General: Use, Pick up, Drop, Carry, Give, Put away.
​*Force: Push, Pull, Knock over, Paw.
​
* Barriers: Open door, Close door, Lock / Unlock.
​
* Alteration: Dig, Scratch, Shake (to dry/destroy).

​## 3. Investigation Class
​
Actions used to gather data or find hidden "flags" in the game world.

​* Sensory: Sniff, Listen / Perk ears, Taste, Watch.

​* Active: Search for, Investigate, Track.

​## 4. Communication & Social Class
​
Actions that influence NPCs (Agents) or the narrative state.
​
* Vocal (Human/Shared): Speak, Yell / Call.

​* Vocal (Canine): Bark, Growl, Howl, Whine / Whimper.

​* Body Language: Wag tail, Point, Become submissive to, Beguile / Beg.

​* Tactile: Pet / Scratch / Pat, Nudge / Nuzzle, Lick.

​## 5. Biological Class
​
Actions that affect the character's internal stats (Hunger, Health, Cleanliness).

* Consumption: Eat, Drink.

​* Maintenance: Roll in/on (scent marking/masking), Roll over, Scratch (self).

​## 6. Combat / Defensive Class
​
Actions used specifically for conflict or evasion.
​
* Offensive: Bite, Pounce (can be specialized versions of "Use" or "Jump").
​* Defensive: Hide, Growl (as a warning), Run from.

​Implementation Tip: The "Agent" Filter
​When coding these, you can use a simple boolean check to determine if an action is available based on the character type:

Action Class Implementation Note

Locomotion Dogs are faster in Run, Humans are better at Crawl.

Investigation Dogs receive "Scent Trails" during Sniff; Humans receive "Text Clues" during Investigate.

Interaction If Agent == Dog, Pick up is limited to the mouth (cannot hold items while speaking).