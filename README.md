# Monsters Matter
*Monsters Matter is the capstone data science project of the owner's DSC 80 class at UCSD. It begins with some EDA and continues by conducting hypothesis tests, creating/improving models, and ends with a fairness analysis. The focus of this project is to evaluate the significance of a Jungler's early-game performance on the outcome of a League of Legends match.*

*Author: Quinn Sullivan*

## Introduction

### Surrounding Context and Intro to Data

League of Legends (LoL) is an established multiplayer online battle arena (MOBA) game with a long-flourishing esports scene and millions of daily active players. We will work with a data set developed by Oracle's Elixir containing player and match information from thousands of 2022 professional League of Legends (LoL) matches.

The information we'll be using largely pertains to the player in their team's **"jungler"** role. This player roams the less-active areas of the arena accumulating resources and occasionally joins their teammates to assist in applying pressure or to counter enemy aggression. The role of the jungler is thus to be the glue that holds their team together, which means that a team's likelihood to win is largely dependent on their jungler's performance.

League of Legends (LoL) is also known to be a "snowball-y" game in that when a player contributes to team objectives (i.e. killing an opponent or defeating minions), that player is rewarded with experience points (xp) and gold which makes them more powerful and thus a stronger contributor to team objectives (a player essentially becomes more powerful by doing well). As such, the early part of a League of Legends game is particularly vital to a team's likelihood to win, and it's the part of the game we'll focus on in this project.

The core question we are interested in is **how a jungler's early-game performance affects key team performance metrics and match outcomes**. We will find our answer by employing data analysis techniques to verify the impact of a jungler's early-game performance on their team's winning chances. Then, we will attempt to predict, using a classification model, whether or not a team wins and/or achieves ceratin team performance metrics based on their jungler's early-game performance. This predictive model can elevate a team's strategic decision-making through the mid-game by informing their jungler of the most important of their duties and identifying how much risk a team needs to take to maximize their winning chances.

### Introduction of Columns

This dataset includes plenty of columns which describe match context, player stats at various timestamps, match outcomes and more from League of Legends esports matches. It has 150,228 rows, each within a 12-row, one-game group representing the 10 players in that game along with each team's overall stats. Below are some descriptions of the columns we're interested in:
- `gameid`: Unique identifier between matches played. Each unique `gameid` is associated with exactly 12 rows (breakdown of those rows above)
- `league`: Describes which esports league a match was played in (e.g. League of Legends Continental League)
- `result`: Indicates whether a particular player/team won or lost. 1 represents a win and 0, a loss.
- `side`: For a given match, differentiates which team is based in the bottom-left or top-right corners of the map (blue or red respectively).
- `position`: Identifies which of the 5 positions a player is playing in (top lane, middle lane, bottom lane, support, jungler). Team columns are marked `team` here, and we will only be interested in jungler or team rows.
- `killsat20`: Quantifies the number of kills a player/team has collected within the first 20 minutes of the match.
- `deathsat20`: Quantifies the number of deaths a player/team has suffered within the first 20 minutes of the match.
- `assistsat20`: Quantifies the number of assists a player/team has colelcted within the first 20 minutes of the match.
- `csat20`: Quantifies the number of minions or jungle monsters a player/team has defeated within the first 20 minutes of the match.
- `firstbloodkill`: Indicates whether a player/team secured the first kill of that match.
- `firstbloodvictim`: Indicates whether a player/team suffered the first death of that match.
- `firsttower`: Indicates whether a team was the first to destroy a tower that match.

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Because we're only interested in the above columns, we first throw away all columns other than `gameid`, `league`, `result`, `side`, `position`, `killsat20`, `deathsat20`, `assistsat20`, `csat20`, `firstbloodkill`, `firstbloodvictim`, and `firsttower`. We'll only keep rows corresponding to team rows and Jungler player rows since that's the only position we're interested in.

Unfortunately, we find that after filtering columns and rows, we have about 8,000 missing values in four of our columns and over 25,000 missing values in another three. Because our filtered data only has about 50,000 rows, we'll have to handle this missingness carefully, which will be done later in the project.

Here is the head of our cleaned dataframe:

<div style="overflow-x: auto; max-width: 100%;">
  <table>
    <thead>
      <tr>
        <th><strong>gameid</strong></th>
        <th><strong>league</strong></th>
        <th><strong>result</strong></th>
        <th><strong>side</strong></th>
        <th><strong>position</strong></th>
        <th><strong>killsat20</strong></th>
        <th><strong>deathsat20</strong></th>
        <th><strong>assistsat20</strong></th>
        <th><strong>csat20</strong></th>
        <th><strong>firstbloodkill</strong></th>
        <th><strong>firstbloodvictim</strong></th>
        <th><strong>firsttower</strong></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>ESPORTSTMNT01_2690210</td>
        <td>LCKC</td>
        <td>0</td>
        <td>Blue</td>
        <td>jng</td>
        <td>2.0</td>
        <td>2.0</td>
        <td>3.0</td>
        <td>116.0</td>
        <td>0.0</td>
        <td>0.0</td>
        <td>NaN</td>
      </tr>
      <tr>
        <td>ESPORTSTMNT01_2690210</td>
        <td>LCKC</td>
        <td>1</td>
        <td>Red</td>
        <td>jng</td>
        <td>1.0</td>
        <td>1.0</td>
        <td>5.0</td>
        <td>142.0</td>
        <td>0.0</td>
        <td>0.0</td>
        <td>NaN</td>
      </tr>
      <tr>
        <td>ESPORTSTMNT01_2690210</td>
        <td>LCKC</td>
        <td>0</td>
        <td>Blue</td>
        <td>team</td>
        <td>5.0</td>
        <td>7.0</td>
        <td>10.0</td>
        <td>631.0</td>
        <td>NaN</td>
        <td>NaN</td>
        <td>1.0</td>
      </tr>
      <tr>
        <td>ESPORTSTMNT01_2690210</td>
        <td>LCKC</td>
        <td>1</td>
        <td>Red</td>
        <td>team</td>
        <td>7.0</td>
        <td>5.0</td>
        <td>22.0</td>
        <td>715.0</td>
        <td>NaN</td>
        <td>NaN</td>
        <td>0.0</td>
      </tr>
      <tr>
        <td>ESPORTSTMNT01_2690210</td>
        <td>LCKC</td>
        <td>0</td>
        <td>Blue</td>
        <td>jng</td>
        <td>1.0</td>
        <td>0.0</td>
        <td>0.0</td>
        <td>148.0</td>
        <td>0.0</td>
        <td>0.0</td>
        <td>NaN</td>
      </tr>
    </tbody>
  </table>
</div>

**Note:** Although we could convert the `result`, `firstbloodkill`, `firstbloodvictim`, and `firsttower` columns to boolean since their unique meaningful values are `0` and `1`, we prefer to keep them numeric for modeling purposes later.

### Univariate Analysis

As part of our data exploration, we've plotted a few distributions of relevant variables to cement our understanding of the data (they're interactive!). Here's one of them:

<iframe
  src="assets/Univariate1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

It appears that the number of kills one would expect a jungler to find in the first 20 minutes of a match is roughly normal with a floor effect and a long rightward tail (presumably for games with some confounding circumstances). This is to be expected, so we can be pretty confident in claiming that this column aligns with reality.

We were also curious about the various esports leagues in our data:

<iframe
  src="assets/Univariate2.html"
  width="800"
  height="800"
  frameborder="0"
></iframe>

### Bivariate Analysis

### Interesting Aggregates



## Assessment of Missingness

### NMAR Analysis

### Missingness Dependency

`firsttower` is MD in rows where it isnt missing for that player's team

## Hypothesis Testing



## Framing a Prediction Problem



## Baseline Model



## Final Model



## Fairness Analysis