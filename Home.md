Welcome to the ultimate-matchups-fe wiki! This will be an info dump for now. I'll considering organizing this in the future.

## What does it mean for a user to be verified?
When people access the API to collect MU charts from the userbase, there needs to be a system in place to filter out charts released by skilled/knowledgeable players. Without such a system, it would be possible for inexperienced players to taint the results with unlikely/uninformed charts, or for players to “campaign” by spamming the site with multiple charts to inflate/deflate a character’s MU scores. The solution is to create a verification system not unlike that of Twitter, where users can apply to be denoted as "verified" (NAME PENDING). This will indicate that they are either
 1. a player who has achieved significant competitive success in the community
 2. a player who has demonstrated strong knowledge about the game

With this system in place, analysts will be able to access the API and choose to filter the results with "trustworthy" data. 

The verification process is something we will have to plan out. For now, players will be able to request a verification in their settings page. The user can provide a message that gives an explanation as to who they are and why they think they deserve to be verified. From there, the request will be pending until a user with a MANAGER role approves or denies the request. We will use email to communicate with the user while performing a "background check" on the user to see if they are who they say are.

A person (who goes by the name PureFire) who made MU chart-based tier lists in the past used the following criteria to determine whether he should add a player’s MU chart to the spreadsheet:
 - Ranked on the PGR or Orionrank during Ultimate's lifespan		
 - Players listed as a Hidden Boss on Orionstats 2020 or 2021 TTS		
 - Players who qualified for Orionrank 2015 - 2021 (see TTS sheets)		
 - Players who have won an Orionrank, PGR, or National event in Ultimate's lifespan
 - Players ranked Top 150 on 1000rank for 2019		
 - Players ranked Top 150 on Echorank for 2019 or 2020		
 - Players ranked worldwide in a different Smash game at some point in time		
 - A Top 5 player of a specific character by results		
 - A Player who is a top 5 player of a specific character while co-maining them with a specific character or are/have been considered a notable player of that specific character
 - Players ranked in US, EU, MX, AUS, CA, SA, or JP in Ultimate's lifespan		
 - Players ranked in EU, MX, AUS, CA, or JP at the end of S4's lifespan		
 - Players who placed Top 16 at an offline S Tier or Supermajor (as shown on PGR or Orionrank)		
 - Players who placed Top 8 at a wifi S Tier		
 - Players ranked Top 25 on the WWRs for Ultimate (2019 and earlier)		
 - Players ranked on the WWR for Ultimate (2020 and later)		
 - Players valued highly within their region on Orionrank 2020/2021

This criteria is effective at filtering out “skilled” players (players who achieved some degree of competitive success in the Smash community). We will have to come up with our own precise criteria for determining "knowledgeable" players. People who are "knowledgeable" could include:
 - People who have written articles/made analysis videos
    - Say, people who write for https://www.pgstats.com/
 - Professional Smash coaches
 - Commentators
 - Tournament Organizers
 - Content creators


## What languages do want to translate the site in?
I want as many as possible. However, there are six languages I have deemed critical:
  - English
  - Japanese
  - Spanish
  - French
  - German
  - Dutch

The United States, Japan, Mexico and France are the best regions in the world to play Super Smash Bros. Ultimate, as all of these regions have regular tournaments and multiple internationally-recognized competitors. There is also significant talent in the Netherlands and Germany.

It is continually astounds me that there seems to be no Chinese-speaking players who have had competitive success in Smash. [They do run tournaments over there](https://www.youtube.com/watch?v=3SlM9pNdsN0)... I'm tempted to include Mandarin in the list of critical languages just because of the enormous population over there. I dunno.

Looks like Red can speak Tagalog and Waray Waray, so we'll get those off the bat, woohoo!

Some people to consider asking translations from:
 - Spanish: [AdrianYogi](https://mobile.twitter.com/adrianyogi). He wrote the translation for [this video](https://www.youtube.com/watch?v=btyqVMV1wLI).
 - Japanese: [AkitoBass](https://twitter.com/AkitoBass). A Japanese translator and fighting game enthusiast. He conducted an interview between an American smash player and a Japanese smash player in [this video](https://www.youtube.com/watch?v=Qye8PdRhoko&t=585s).

## What do the numbers mean in MU charts?
Our recommendations are to primarily use the tiers ±1, ±2, and even. For matchups that are advantageous for one character but not overwhelmingly so, use ±1. For matchups that are advantageous enough to the losing player may want to consider picking a different character, choose ±2. If the matchup is more extreme, then use ±3 or ±4.

It is extremely rare for players to deem a matchup ±5 or ±6. While we the editor will allow for such extreme matchup evaluations, we encourage severe discretion when considering them.

### What is Even/Losing and Even/Winning?
Some players introduce a tier with a name like this (or similar names like "Even/Slight Loss" or "Even or Losing"). There are two ways I've seen players use such a tier:
 1. Some players feel confident enough in their matchup evaluations that they want even more granularity than what is possible with the +0.5/0/-0.5 system
 2. Or in some cases, it seems to be used to reflect a lack of confidence or "fuzziness" in the chart (for cases where a player is like "I _think_ this matchup is even, but if anybody wins, it's my character, and I want to reflect that possibility in my chart")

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