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

This dataset includes 