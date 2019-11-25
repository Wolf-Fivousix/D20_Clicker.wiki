### Background:

Incremental games creeped up with unknown titles like Cow Clicker and Candy Box!. But it wasn't until Cookie clicker in 2013 that the genre consolidated itself in the game industry. Also known as Idle Games and Clicker Games, the simple concept, straight forward and always positive progression makes for a very welcoming game.
The basic concept for D20 Clicker is clicking (or not...) on the dice and generating points. The points you get are based on the current number of the dice. With said points you can buy upgrades that will click on the dice
automatically and produce points every second. The cycle repeats.

### Functionality & MVP:

Users will be able to:

* Click on the dice.
* Click on the plates for upgrades.
    
In addition the project also allows you to:

* Keep your progress between page refreshes.
* Reset your progress to get boosters for increased points.
* Export/Import your progress between computers.
### Wireframe
![Project Wireframes](https://github.com/Wolf-Fivousix/D20_Clicker/blob/master/D20_Clicker_Wireframe.png?raw=true)
### Architecture and Technologies:
D20 Clicker is fully implemented in JavaScript for the game logic.
CSS for effect rendering.


### Implementation Timeline:
#### Day 1)
* Setup skeleton.
* Display Dice (D20) Image.
* D20 is clickable.
* Displays currency counter.
* Updates currency counter with each click.

#### Day 2)
* Display Upgrade plates.
* Make Upgrade Plates clickable.
* Implement price escalation logic.
* Make plates generate currency.

#### Day 3)
* Save progress to browser cookies. (allows progress to not be lost.)
* Finish stylings.
* Heroku Push.

#### Bonus Features:
* Add ability to export/import saves.