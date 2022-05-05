### Recommendations for most players
Our recommendations are to primarily use the ±1, ±2 and 0 tiers. Use the "0" tier for matchups that are even; that is, matchups that do not provide a significant advantage for either character. For matchups that are advantageous for one character but not overwhelmingly so, use ±1. For matchups that are disadvantageous enough for the losing player that they may want to consider picking a different character, choose ±2. If the matchup is more extreme, then use ±3 or ±4.

It is extremely rare for players to deem a matchup ±5 or ±6. While we the editor will allow for such extreme matchup evaluations, we encourage severe discretion when considering them.

### What is Even/Losing and Even/Winning?
Some players introduce a tier with a name like this (or similar names like "Even/Slight Loss" or "Even or Losing"). There are two ways I've seen players use such a tier:
 1. Some players like having even more granularity than what is possible with the +0.5/0/-0.5 system
 2. Some players want to indicate a lack of confidence or "fuzziness" in the chart (for cases where a player is like "I _think_ this matchup is even, but if anybody wins, it's my character")

Delineating matchups this precisely is not common among the playerbase and I don't think that most users will find the need for this tier. But we still wanted to allow it for the players who like using it.

### This is all quite vague. Can you be more precise about the meaning of each tier?
Sure! Our recommended interpretation is the following: assuming two players are of equal skill and play 100 matches for a given matchup, the expected win/loss ratio is:
 - -2.0: 40/60
 - -1.0: 55/45
 -    0: 50/50
 - +1.0: 55/45
 - +2.0: 60/40

Following this pattern, you can see that a +3 would equate to 65/35, a +4 would equate to 70/30, and so on. The half tiers are as you'd expect:
 - -1.5: 57.5/42.5
 - -0.5: 52.5/47.5
 - +0.5: 47.5/52.5
 - +1.5: 42.5/47.5

Then Even/Losing would represent an expected win/loss ratio of 51.25/48.75, while Even/Winning would represent an expected win/loss ratio of 48.75/51.25.

### The probability of winning a set (WARNING: math ahead!)
When interpreting matchup scores statistically, it is important to understand how the probability corresponds to the chance of winning a set, not just a single game. Assuming that a 55/45 matchup means that you have a 55% chance of winning each game (this does not account for the complications introduced by stage selection but bear with me), then what is the chance that you win a set?

The answer is NOT 55%! In fact, in depends on how many games you need to win. For a best of 3, you need to consider all the possible ways you can win two games. There are three ways:
 - you win the first two games
 - you win the first and third games
 - you lose the first game and win the second and third games

If you do the math to calculate the probability for all three cases and sum these probabilities, you find that you have approximately a 57.5% of winning a best-of-three if you have a 55% chance of winning each game. If you do best-of-five, your chances of winning are approximately 59.3%. In general, the more games you need to win to win a set, the more likely you will win if the matchup is advantageous.

If the MU is 60/40, then you have a 64.8% chance of winning a best-of-three and a 68.3% chance of winning a best-of-five.

I made a [very nice interactive graph](https://www.desmos.com/calculator/jcq5z451ed) using Desmos for those who might like to explore these probabilities in more detail.