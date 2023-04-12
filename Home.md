**Current Scenes**

![image](https://user-images.githubusercontent.com/99156058/222819420-bcef252b-2da7-4c9d-aab8-8933ef180c94.png)


***

**Mockups of Scenes**
![image](https://user-images.githubusercontent.com/99156058/222809711-908cd793-1c09-433b-9b5c-40d292aecee2.png)
✓ Difficulty Selection

✓ Main Menu

X Ship Interaction

X Planet Interaction

✓ Navigation Map

***

**Map**
The Navigation Map will be the standard page for all activities, with iFrames being loaded to show ship/planet interactions. 
Some quests will appear as radio waves coming from planets, others will appear when you arrive at a planet.

✓ Turn Starmap background into a GIF/Video

***

**Factions**
[Abridged From Spore Wiki Fiction Pages](https://spore.fandom.com/wiki/)
* New Republic: The strongest faction and controls the most territory. Your allies may help you in fights anywhere, not just in your own territory.
* Tar Kuuraen: The medium sized faction. Your allies may help you in fights but only in your own territory.
* Enklima Force: Criminal faction, if your are also a criminal, you may be able to leverage this is some situations, but you should never trust them as they may betray you.
* Cyrannian Syndicate: Sentient robot faction
* Independent: Non-Faction and Non-Pirate entities, rare events as faction relations should play a big role.
* Crisis: End game crisis of scaling difficulty.
<img width="474" alt="image" src="https://user-images.githubusercontent.com/99156058/222813276-2fba6e16-fca2-4bc0-803a-b65de4b89ee9.png">

***
**Crisis** 
Crisis is what the end game boss will be referred to as. Some Crisis' will try to destroy the sun, other Crisis' will infect planets and ships like [the Flood](https://www.halopedia.org/Indulgence_of_Conviction). Others will destroy everything in their path.

The Crisis will happen at a random point determined where `Crisis Date = Difficulty Multiplier * Constant + Constant` and the crisis itself will be determined by using a scale of `1-100` where every 20 points is a different boss, the Crisis Value will be a value calculated by `Crisis Value = Wealth * Constant + Difficulty Multiplier * Constant` where wealth is equal to every reward the player receives throughout the game. Even if they sell the item, their wealth will not decrease. This encourages the player to make more tactical decisions in order to succeed, especially on harder difficulties.

**End Game Crises'**
[Abridged From Stellaris](https://www.fandomspot.com/stellaris-hardest-crises/)
1. The Unbidden
2. Prethoryn Scourge
3. Contingency
4. Galactic Nemesis
5. The Lag

***

**Ship/Planet Models**
http://millionthvector.blogspot.com/p/free-sprites.html

***

**Events**
[Abridged From FTL](https://ftl.fandom.com/wiki/)

There will be three main types of events:
* Random Events: Events that appear on arrival in a sector/planet
* Standard Events: Story events that appear based on the `Current Day/Crisis Date` value
* Radio Events: Random Events that can occur in transit to another sector, these will always be in a far away system offering potential rewards.

***

**Gamestate Saving**

All values will be saved in session storage, so that even if the user refreshes their page, their gamestate is still there. We may implement a save/load system where the user can save an encrypted gamestate to their clipboard. This will allow them to save it to a text file and come back later to play some more.