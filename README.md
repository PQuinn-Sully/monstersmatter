# Monsters Matter
*Monsters Matter is the capstone data science project of the owner's DSC 80 class at UCSD. It begins with some EDA and continues by conducting hypothesis tests, creating/improving models, and ends with a fairness analysis. The general scope of this project is to evaluate the significance of a Jungler's early-game performance on the outcome of a League of Legends match.*

*Author: Quinn Sullivan*

## Introduction

### Surrounding Context and Intro to Data

**League of Legends** (LoL) is an established multiplayer online battle arena (MOBA) game with a long-flourishing esports scene and millions of daily active players. We will work with a data set developed by Oracle's Elixir containing player and match information from thousands of 2022 professional League of Legends (LoL) matches.

The information we'll be using largely pertains to the player in their team's **jungler** role. This player roams the less-active areas of the arena accumulating resources and occasionally joins their teammates to assist in applying pressure or to counter enemy aggression. The role of the jungler is thus to be the glue that holds their team together, which means that a team's likelihood to win is largely dependent on their jungler's performance.

League of Legends (LoL) is also known to be a *snowball-y* game in that when a player contributes to team objectives (i.e. killing an opponent or defeating minions), that player is rewarded with experience points (xp) and gold which makes them more powerful and thus a stronger contributor to team objectives (a player essentially becomes more powerful by doing well, which begets doing even more well). As such, **the early part of a League of Legends game is particularly vital to a team's likelihood to win**, and it's the part of the game we'll focus on in this project.

The core question we are interested in is **how a jungler's early-game performance relates to key team performance metrics and match outcomes**. We will find our answer by employing data analysis techniques to examine the association between a jungler's early-game performance and their team's winning chances. Then I build and improve a classifier to predict whether a team's jungler wins, using
jungler performance and team-level indicators as features. This predictive model can elevate a team's strategic decision-making through the mid-game by informing their jungler of the most important of their duties and identifying how much risk a team needs to take to maximize their winning chances.

### Introduction of Columns

This dataset includes plenty of columns which describe match context, player stats at various timestamps, match outcomes and more from League of Legends esports matches. It has 150,228 rows, each within a 12-row, one-game group representing the 10 players in that game along with each team's overall stats. Below are some descriptions of the columns we're interested in:
- `gameid`: Unique identifier between matches played. Each unique `gameid` is associated with exactly 12 rows (breakdown of those rows above)
- `league`: Describes which esports league a match was played in (e.g. League of Legends Continental League)
- `result`: Indicates whether a particular player/team won or lost. 1 represents a win and 0, a loss.
- `side`: For a given match, differentiates which team is based in the bottom-left or top-right corners of the map (blue or red respectively).
- `position`: Identifies which of the 5 positions a player is playing in (top lane, middle lane, bottom lane, support, jungler). Team columns are marked `team` here, and we will only be interested in jungler or team rows.
- `killsat20`: Quantifies the number of kills a player/team has collected within the first 20 minutes of the match.
- `deathsat20`: Quantifies the number of deaths a player/team has suffered within the first 20 minutes of the match.
- `assistsat20`: Quantifies the number of assists a player/team has collected within the first 20 minutes of the match.
- `csat20`: Quantifies the number of minions or jungle monsters a player/team has defeated within the first 20 minutes of the match.
- `firstblood`: Indicates whether a team secured the first kill of that match
- `firsttower`: Indicates whether a team was the first to destroy a tower that match.

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Because we're only interested in the above columns, we first throw away all columns other than `gameid`, `league`, `result`, `side`, `position`, `killsat20`, `deathsat20`, `assistsat20`, `csat20`, `firstblood`, and `firsttower`. We'll only keep rows corresponding to team rows and Jungler player rows since that's the only position we're interested in.

Unfortunately, we find that after filtering columns and rows, we have about 8,000 missing values in four of our columns and **over 25,000 missing values** in another three. Because our filtered data only has about 50,000 rows, we'll have to handle this missingness *carefully*, which will be done later in the project.

One of these rows, `firsttower`, is actually *missing by design* in some rows. It's only marked at the team-level, so we can give the rows that correspond with an individual member of that team a `firsttower` value based on what their team has. If their team's value is missing, we'll keep individual players' values missing too. We'll have to remember that this means *this player's team claimed the first tower*, not this player themselves.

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
        <th><strong>firstblood</strong></th>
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
        <td>1.0</td>
        <td>1.0</td>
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
        <td>1.0</td>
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
        <td>0.0</td>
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
      </tr>
    </tbody>
  </table>
</div>

**Note:** Although we *could* convert the `result`, `firstblood`, and `firsttower` columns to boolean since their unique meaningful values are `0` and `1`, we prefer to keep them numeric for modeling purposes later.

### Univariate Analysis

As part of our data exploration, we've plotted a few distributions of relevant variables to cement our understanding of the data (they're *interactive!*). Here's one of them:

<iframe
  src="assets/Univariate1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

It appears that the number of kills one would expect a jungler to find in the first 20 minutes of a match is skewed to the right with a floor effect and a long rightward tail (presumably for games with some confounding circumstances). This is to be expected, so we can be pretty confident in claiming that this column aligns with reality.

We were also curious about the various esports leagues in our data:

<iframe
  src="assets/Univariate2.html"
  width="800"
  height="700"
  frameborder="0"
></iframe>

This breakdown also mostly behaves as expected, but I was surprised at how *many* leagues there are that hosted between 150 and 200 games in 2022. I would've thought that only a small handful of leagues coordinate the vast majority of professional League of Legends matches, but the data definitely disagrees with that presumption. That said, there doesn't seem to be anything *obviously* wrong with this distribution either, so we'll accept a small change in our worldview and move on (though we will be seeing a return of this chart later).

### Bivariate Analysis

I've also done some exploration into how columns interact.

<iframe
  src="assets/Bivariate1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

It seems like one is **significantly** more likely to win a professional League of Legends match if their team manages to secure that match's first kill. This observation is helpful - we will verify its meaning later on, justifying its use as a model feature.

I was curious how the joint distribution of kills and deaths at the 20 minute mark looked.

<iframe
  src="assets/Bivariate2.html"
  width="700"
  height="700"
  frameborder="0"
></iframe>

It seems that most junglers tend to secure at most 3 kills and suffer at most 3 deaths in the first 20 minutes, though there certainly are some *major* exceptions to that rule. I cut off the density histogram to exclude players with more than 7 kills or deaths since that region was so sparse. In fact, as we saw in the Univariate analysis section above, there were players that managed to achieve as many as *14 kills* in the first 20 minutes, so it's worth keeping in mind that **the tail behavior of this marginal distribution isn't communicated through this heatmap.**

### Interesting Aggregates

Given that destroying towers is an explicit objective for a League of Legends team, it almost certainly has an effect on a team's likelihood to win and also probably interacts in meaningful ways with players' implicit objectives. Below is some aggregate data: the first column represents whether or not a jungler's team managed to destroy the first tower in that match, the next few represent some of that jungler's implicit objectives, and the final column represents winrate.
<div style="overflow-x: auto; max-width: 100%;">
  <table>
    <thead>
      <tr>
        <th>firsttower</th>
        <th>Mean assists at 20</th>
        <th>Mean CS at 20</th>
        <th>Mean deaths at 20</th>
        <th>Mean kills at 20</th>
        <th>Win rate</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>0.0</td>
        <td>2.321944</td>
        <td>122.660217</td>
        <td>1.681831</td>
        <td>1.479094</td>
        <td>0.316153</td>
      </tr>
      <tr>
        <td>1.0</td>
        <td>3.173667</td>
        <td>126.543086</td>
        <td>1.122511</td>
        <td>1.987258</td>
        <td>0.683847</td>
      </tr>
    </tbody>
  </table>
</div>

It's worth noting that the first tower typically falls in the first 7-15 minutes of a League of Legends game, so this aggregate data could reflect **both** the effect of a jungler's great early play on their team's chance to destroy the first tower **and** the effect of winning the first tower on a jungler's ability to work toward implicit objectives after the tower's destruction.   

## Assessment of Missingness

### NMAR Analysis

We don't have much reason to believe that any columns of interest are not missing at random (NMAR). In part, this is because for each column, *missing values almost exclusively depend on which league that match was played in*. There's no good reason a particular league/column combination would be so skewed that its missingness is dependent on its value. It seems plausible that the data collection process simply differed in granularity between leagues and/or matches. Because of this, and because we don't have any good reason to suspect missingness may depend on the values themselves, **we can relatively safely assume there are no NMAR columns in our data**.

### Missingness Dependency

In order to know which missing values are safe to drop and/or impute (beyond the `firsttower` ones that were missing by design), I performed a permutation test to determine whether or not missingness in `killsat20` is affected by the values in `firstblood`. For this permutation test, the null hypothesis is *missingness in a row's* `killsat20` *value is not affected by that row's* `firstblood` *value*. The alternate hypothesis is *missingness in a row's* `killsat20` *value is affected by that row's* `firstblood` *value*. We found a p-value of **0.958**, which means we fail to reject the null hypothesis and conclude that the `killsat20` column is missing completely at random (MCAR) with respect to the `firstblood` column. Below is the distribution that arose from this permutation test:

<iframe
  src="assets/Missingness1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Earlier, I claimed that the values of the `league` column were the largest factor in whether certain entries are missing. This claim didn't come from nowhere, I arrived there by performing the same kind of permutation test for each non-`league` column with missing values and conditioning on `league`. For example, below is the distribution of simulated Total Variation Distance (TVD) under the null hypothesis that *missingness in a row's* `firsttower` *value is not affected by that row's* `league` *value*. It achieved a p-value of 0.001, so we can reject this null hypothesis to conclude that the `firsttower` column is missing at random (MAR) with respect to `league`.

<iframe
  src="assets/Missingness2.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>


## Hypothesis Testing

In the bivariate analysis of the exploratory data analysis section, we saw that teams who managed to secure the first kill of the match seemed to have a higher chance of winning. Let's investigate whether this correlation is a *statistically significant pattern* - not due to mere chance.

We'll run a hypothesis test under the null hypothesis that *in any match, a team's* `firstblood` *value has no impact on that team's* `result` *value* (recall `result` indicates whether or not a team won that match). The alternate hypothesis will be that *in any match, a team's* `firstblood` *value has a positive impact on that team's* `result` *value*. In a world where the null hypothesis is true, we expect that any team has a 50% chance of securing first blood and a 50% chance of winning. Under this model, we generated 10,000 synthetic datasets each with as many games as our original dataset, and tracked the unexpected uplift in proportion of first-blood-achieving teams who won. Below is that distribution along with that uplift from our original dataset.

<iframe
  src="assets/Hypothesis1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

As one can perhaps visually tell, this hypothesis test yielded a p-value of **0**, which certainly beats our threshold of statistical significance at p = 0.05. As such, we can reject the null hypothesis. We should be careful *not to immediately accept the alternate hypothesis*, but rather to conclude that there is some non-trivial relationship between `firstblood` and `result`.

## Framing a Prediction Problem

Now we get to the meat and potatoes of this project - *prediction*! In the following sections, I build and improve a binary classifier that aims to **predict whether or not a particular jungler's team wins a game based on some of their key team/jungler performance metrics at 20 minutes**, namely `killsat20`, `assistsat20`, `deathsat20`, `csat20`, `firstblood`, and `firsttower`. It's worth clarifying that the first blood event and the destruction of the first tower can possibly occur after 20 minutes, but this is *very rare*, so our model will still be useful at exactly the 20 minute mark in the vast majority of matches. This quirk is also unlikely to significantly change the meaning of our data, so we won't worry about it from a data cleaning perspective either. The response column is `result` (whether a team ultimately wins or not). The goal of any League of Legends player (besides to have fun, of course) is to **win**, and trying to predict something players tend to care quite a lot about definitely proved to be interesting. The models I make will be evaluated based on **accuracy** (ratio of correct predictions to total predictions), which is a reasonable metric since we're only dealing with 2 classes and they show up in equal parts.

Part of the reason these features were chosen is that in almost every game, they're known by the 20 minute mark. First blood usually occurs within the first 5-10 minutes of a League of Legends match and the first tower typically falls within the first 15. This means for almost any match, a jungler could theoretically run our model after 20 minutes using known information to have a data-informed idea of whether they're winning or losing.

Before we can start with our models, we need to address the missing values in our data. As was mentioned previously, these missing values are *highly dependent* on the esports league that a match was played in. However, we won't be using the `league` column and all non-`league` columns are actually missing completely at random (MCAR) with respect to each other, so we may consider dropping any games that occurred in leagues with at least one missing value in their `killsat20`, `assistsat20`, `deathsat20`, `csat20`, `firstblood`, and `firsttower` columns. Before trying this, we have about 50,000 team/jungler rows to work with, and after removing these problematic leagues, we keep 24,860 of them (so 12,430 jungler rows). Although this is an unfortunate loss, this seems like enough rows to build a meaningful model, and it's the least abrasive way I can see of handling these missing values. Strictly speaking, this means that **our model may only work for matches that took place in the leagues we keep**, but practically speaking, there's not much reason to think this model wouldn't maintain reasonable accuracy for any 2022 League of Legends esports match. Below is a modification of a plot available in the univariate analysis section above, where the leagues that contained missing values are marked as "removed".

<iframe
  src="assets/framing1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

It's worth noting that the only reason we can safely remove these leagues is that all non-`league` columns are missing completely at random once the `league` column is removed. Only in this case can we be confident that dropping missing won't lead to bias in our data.

## Baseline Model

I created a simple baseline model to begin with, a **binary logistic classifier**, and added a few engineered features to our data. To reiterate, **the goal of this classifier is to predict whether or not a team wins the match based on the status of key team objectives/events and their jungler's performance 20 minutes into the game**. Below is a summary of all features used:
- `killsat20`: Number of kills a jungler has at 20 minutes into the match, quantitative.
- `assistsat20`: Number of assists a jungler has at 20 minutes into the match, quantitative.
- `deathsat20`: Number of deaths a jungler has suffered at 20 minutes into the match, quantitative.
- `csat20`: Number of minions and jungle monsters a jungler has killed 20 minutes into the match, quantitative.
- `firstblood`: Indicator of whether or not a jungler's team secured the first kill of the match, nominal.
- `firsttower`: Indicator of whether or not a jungler's team destroyed the first tower of the match, nominal.
- `kdat20` (**engineered**): Kill/death ratio of a jungler at 20 minutes, quantitative. Zero death junglers given 1 death so as to not divide by 0.
- `adat20` (**engineered**): Assist/death ratio of a jungler at 20 minutes, quantitative. Zero death junglers given 1 death so as to not divide by 0. 

After training using a train/test split of 80%/20%, the model demonstrated an accuracy of **0.712** on the training data and **0.709** on test data. There is little reason to think this model has overfit the data, because not only is it a very simple model, but also because these accuracy numbers are so close. It's a promising sign that such a simple model correctly classified ~70% of points - **let's try to improve the model and squeeze some extra performance out**. 

## Final Model

We'll improve our model by upgrading to a **random forest classifier**, which is better in many ways to our binary logistic classification model, but comes with some hazards. The major advantage that a random forest classifier has over binary logistic classification is that its decision boundary can be arbitrarily complicated - it need not always be a hyperplane as in the logistic classification case. Although this is a great improvement in *theory*, random forests come with some additional considerations. Firstly, there is heightened risk that we can overfit our data, so we'll use **8-fold cross validation** in training. We also now have a hyperparameter to choose, which I'll get explain our process for later. For this final model, we'll use two new engineered features so our list of features now looks like this:

- `killsat20`: Number of kills a jungler has at 20 minutes into the match, quantitative.
- `assistsat20`: Number of assists a jungler has at 20 minutes into the match, quantitative.
- `deathsat20`: Number of deaths a jungler has suffered at 20 minutes into the match, quantitative.
- `'csat20`: Number of minions and jungle monsters a jungler has killed 20 minutes into the match, quantitative.
- `firstblood`: Indicator of whether or not a jungler's team secured the first kill of the match, nominal.
- `firsttower`: Indicator of whether or not a jungler's team destroyed the first tower of the match, nominal.
- `kdat20` (**engineered**): Kill/death ratio of a jungler at 20 minutes, quantitative. Zero death junglers given 1 death so as to not divide by 0.
- `adat20` (**engineered**): Assist/death ratio of a jungler at 20 minutes, quantitative. Zero death junglers given 1 death so as to not divide by 0.
- `fb_and_killsat20` (**engineered**): Number of kills a jungler has at 20 minutes into the match, but only if that jungler's team secured the first kill of that match, quantitative. 0 if no first blood.
- `ka_per_d2_at20` (**engineered**): `kdat20` times `adat20` (in words, kill-assists per square deaths) which serves to quantify how well a jungler performs scaled by how well they're working with their team. Medium kills and medium assists beats high kills and low assists, or vice versa, and deaths are punished heavily, quantitative.

I added `fb_and_killsat20` to have a single metric that could describe, among teams who have an early advantage, the amount by which that team's jungler is contributing to that advantage. The `ka_per_d2_at20` column serves a similar but different purpose, as it loosely describes how well a jungler works with their team.

Our random forest classifier uses a hyperparameter `max_depth`, which dictates the maximum number of "cuts" we can make to successive sub-regions of our data. I performed a hyperparameter search for the best choice of `max_depth` between 1 and 14 (inclusive) to find that a `max_depth` of **3** is optimal, justifying my choice based on the mean accuracy over the validation sets for each of our 8 folds. Below is a visualization of the mean validation accuracy for each choice of `max_depth`:

<iframe
  src="assets/Finalmodel1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Unfortunately, *this model performed worse than the binary logistic regression model*, achieving a mean validation accuracy of **0.712** across the 8 folds and a test accuracy of **0.703**. The deadline for this project is close enough that I'm going to leave the final model here, but perhaps I'll come back and try to continue improving it in the future.

## Fairness Analysis

It's important that a model performs reasonably well for each "group" it aims to make predictions about, so in this section we'll identify whether or not junglers that win but have 4 or more deaths at 20 minutes are classified about as well as those who win and have 3 or fewer deaths at 20 minutes. For simplicity, let's say that **group A** is the group of junglers who win and have 4 or more deaths, while **group B** is the group of junglers who win and have 3 or fewer deaths. One would expect a jungler with more deaths to lose more often, so this should test the model's ability to ignore high death counts if other metrics are perhaps more telling of player/team success.

To conduct this fairness analysis, we will compare using recall, which checks the proportion of correctly predicted wins per actual number of wins. Our null hypothesis is *Our model should deliver the same recall for **group A** as **group B**, and any observed difference is due to random chance*, whereas our alternative hypothesis is *Our model is less likely to correctly predict a win for members of **group A** than it is for those in **group B***. We'll take p = 0.05 as our level of statistical significance.

After running this test, we arrived at a p value of **0.0054**, so we can reject the null hypothesis and conclude that something non-trivial must be happening to cause the difference in recall between group A and group B.
**TODO GO THROUGH PRINT STATEMENTS IN NOTEBOOK, ADD SOME PLOTS WHERE THEY'D BE NICE, GO THROUGH WEBSITE WORDS AND STYLE, CROSS-CHECK WITH GOOD EXAMPLE, WHEN READY TO TURN IN MAKE SURE PLOTS MATCH WITH NOTEBOOK**