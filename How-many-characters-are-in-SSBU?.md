Determining how many characters are in the game is actually a difficult task. This makes it difficult for people like us, who have to choose a number of characters to display in the Matchup Chart Editor.

The first source of ambiguity comes from the presence of _Echo Fighters_.

## Echo Fighters

Echo Fighters are characters whose movesets, animations, assets, and other attributes are very similar. Examples include Marth and Lucina, Ken and Ryu, and Peach and Daisy. In practice, we can classify Echo Fighters into one of three classes:

 1. In some cases, the characters are **exactly the same**. Characters for whom this is the case are Peach & Daisy or Simon & Richter. However, these characters have individual spots on the game's character select screen. Should we allow users to place them separately in the Matchup Chart Editor even though they should have the exact same matchup spread with every character?
 2. In other cases, the characters are **mostly the same**, but have one or two key differences that have obscure relevance. Pit and Dark Pit are a perfect example. There moveset is exactly the same except for two moves; they each can shoot a projectile that has considerably different behavior, and they have a Side Special that have different knockback angles. In most matchups, these differences will not matter. But occasionally, Dark Pit's faster-moving and harder-hitting arrows can have an advantage in a matchup.
 3. Finally, some Echo Fighters have **enormously impactful differences that easily make them different characters**. Marth and Lucina are a perfect example. Marth has a "tipper" mechanic where his moves do more damage and more knockback if you hit the tip of his sword. Lucina, on the other hand, does the same damage no matter where you hit the opponent. In practice, this difference has proven to have enormous consequences, and most players consider Marth to be _considerably worse_ than Lucina due to his inconsistent damage and power.

The other source of ambiguity in the roster size comes from the character-swap mechanic.

## Character-Swap
There are two characters on the character select screen who feature a "character-swap" mechanic. For example, Pokemon Trainer is actually three complete characters in one package; the player plays as Squirtle, Ivysaur, or Charizard, and by pressing down special, the player can swap from one of the three Pokemon to another. Pyra/Mythra have the exact same mechanic, but with two characters (Pyra and Mythra) instead of three.

This makes it difficult because a player _could_ choose to play Squirtle only and never swap to another Pokemon when playing Pokemon Trainer. Then should we consider Pokemon Trainer to actually be four distinct characters? 

## Can you list all of the characters who lead to ambiguity in the roster size?

Here are all of the characters that lead to ambiguity in the roster size for Super Smash Bros. Ultimate:
 - Peach, Daisy (Echo Fighters)
 - Samus, Dark Samus (Echo Fighters)
 - Simon, Richter (Echo Fighters)
 - Pit, Dark Pit (Echo Fighters)
 - Pokemon Trainer, Squirtle, Ivysaur, Charizard (Character-Swap)
 - Pyra/Mythra, Pyra, Mythra (Character-Swap)

Technically, [the official Super Smash Bros. Ultimate web site](https://www.smashbros.com/en_US/fighter/) considers Marth & Lucina, Chrom & Roy, and Ken & Ryu to be Echo Fighters. However, the competitive community unanimously considers these six characters to be completely distinct due to the many impactful differences in their moveset attributes.

## Our solution

Which of these characters, then, should be distinct characters in our MU editor? The solution I suggest **is to let the user decide which characters are distinct**. We will let the user toggle each pair/triplet/quadruplet individually as a setting in the options modal.

## My opinion

This doesn't matter, I just added this here in case you were curious. If it were up to me, here are the characters I would consider distinct:
 - Peach, Daisy: Characters are the same
 - Simon, Richter: Characters are the same
 - Samus, Dark Samus: Characters are distinct
 - Pit, Dark Pit: Characters are distinct
 - Pokemon Trainer: Do not count individual Pokemon as separate characters
 - Pyra/Mythra: Do not count Pyra/Mythra as separate characters

In my opinion, Pyra and Mythra are just extensions of each other's moveset and should be considered one character when creating MU charts. The same goes for Pokemon Trainer. I don't make a separate character slot for Fox if my opponent chooses to never use Fox's Utilt, do I? The same goes for Pokemon Trainer and Pyra/Mythra.

## Okay, so how many characters are in Super Smash Bros. Ultimate?
**If a players sets the toggles so that all Echo Fighters are Character-Swap characters are distinct, then there are 91 characters in Super Smash Bros. Ultimate.**

## One more thing about character swap
Some players who consider the three Pokemon to be distinct characters do something that I personally do not like: they rank the individual Pokemon in matchups charts NOT by how well the Pokemon would do if you use it by itself for an entire match, but instead on how effectively the Pokemon counters a character when the Pokemon is used with the other two Pokemon.

This leads to confusing situations. I've seen charts were a player (say a Sheik player) creates a MU chart where they list
 - Pokemon Trainer as an even MU
 - Squirtle as a **losing** MU
 - Ivysaur and Charizard as **winning** MUs

Does this player think that it's better for a Pokemon Trainer to use Squirtle only instead of using all three Pokemon? No, they don't. How confusing!

I strongly dislike this practice and am considering discouraging it in the About section in for the web site.