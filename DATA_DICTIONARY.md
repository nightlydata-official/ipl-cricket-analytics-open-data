# Data dictionary: IPL Cricket Analytics Open Data

Version 2027.01.01. Machine-readable copy: `datapackage.json`.

## player-value

Every player in every season: runs beyond an ordinary player on the same balls and win chance added, batting and bowling

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `team` | string | Franchise (latest name) |
| `matches` | integer | Matches |
| `batting_runs_above_ordinary` | number | Runs made beyond an ordinary batter on the same balls |
| `batting_win_chance_added` | number | Win chance added with the bat, 1 = a whole match |
| `bowling_runs_saved` | number | Runs conceded fewer than an ordinary bowler on the same balls |
| `bowling_win_chance_added` | number | Win chance added with the ball, 1 = a whole match |

## batting-pairs-value

Batting pairs by runs added beyond an ordinary pair, last three seasons

| column | type | meaning |
|---|---|---|
| `batter_one` | string | First of the pair |
| `batter_two` | string | Second of the pair |
| `team` | string | Franchise (latest name) |
| `runs_above_ordinary` | number | Runs beyond an ordinary pair on the same balls |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `stands` | integer | Stands together |

## with-and-without

Each side's wins with and without its players, last three seasons

| column | type | meaning |
|---|---|---|
| `team` | string | Franchise (latest name) |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `matches_with` | integer | Matches with the player in the side |
| `wins_with` | integer | Wins with the player |
| `matches_without` | integer | Matches without the player |
| `wins_without` | integer | Wins without the player |

## ground-factors

Runs, sixes and wickets at each ground against an ordinary one (100), since 2022

| column | type | meaning |
|---|---|---|
| `ground` | string | Ground (latest name) |
| `venue_slug` | string | Address of the ground on cricketnightly.com/grounds/ |
| `city` | string | City |
| `matches` | integer | Matches |
| `runs_factor` | integer | Runs, 100 = ordinary ground |
| `sixes_factor` | integer | Sixes, 100 = ordinary ground |
| `wickets_factor` | integer | Wickets, 100 = ordinary ground |
| `average_first_innings` | integer | Average first innings, full matches |

## toss-by-season

Toss choice and results by season

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `matches` | integer | Matches |
| `won_by_toss_winner` | integer | Matches won by the side that won the toss |
| `toss_winner_fielded` | integer | Toss winners who chose to field |
| `won_by_chasing` | integer | Matches won by the side batting second |

## teams

Every franchise, dissolved ones included: matches, wins, finals, titles, first and last season.

| column | type | meaning |
|---|---|---|
| `team` | string | Franchise (latest name) |
| `team_slug` | string | Address of the franchise on cricketnightly.com/clubs/ |
| `code` | string | Short code of the franchise |
| `active` | boolean | True if the franchise still plays |
| `matches` | integer | Matches |
| `won` | integer | Matches or chases won |
| `lost` | integer | Matches lost |
| `finals` | integer | Finals played |
| `titles` | integer | Titles won |
| `first_season` | integer | First season counted |
| `last_season` | integer | Last season counted |

## seasons

Every season: champion, runner-up, matches, scoring rate, average first innings, sixes, hundreds.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `matches` | integer | Matches |
| `champion` | string | Winner of the final |
| `runner_up` | string | Loser of the final |
| `runs_per_over` | number | Runs per six legal balls, extras included |
| `average_first_innings` | number | Average first innings, full matches |
| `totals_of_200` | integer | Totals of 200 or more |
| `sixes` | integer | Sixes |
| `fours` | integer | Fours |
| `hundreds` | integer | Scores of 100 or more |
| `fifties` | integer | Scores from 50 to 99 |
| `highest_total` | integer | Highest total of a side |

## standings

League tables of every season, recomputed: points, wins, no-results, net run rate.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `position` | integer | Place in the league table, or in the batting order |
| `team` | string | Franchise (latest name) |
| `team_slug` | string | Address of the franchise on cricketnightly.com/clubs/ |
| `played` | integer | League matches played, washed-out ones included |
| `won` | integer | Matches or chases won |
| `lost` | integer | Matches lost |
| `no_result` | integer | Matches without a result |
| `points` | integer | Points: 2 a win, 1 a no-result |
| `net_run_rate` | number | Net run rate, recomputed |

## matches

Every match: date, sides, ground, toss, totals, result, player of the match.

| column | type | meaning |
|---|---|---|
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |
| `season` | integer | IPL season, calendar year (0 = career) |
| `date` | string | Date of the match |
| `stage` | string | league, playoff round or Final |
| `match_number` | integer | Number of the league match |
| `team_a` | string | First side |
| `team_b` | string | Second side |
| `ground` | string | Ground (latest name) |
| `city` | string | City |
| `toss_winner` | string | Side that won the toss |
| `toss_decision` | string | bat or field |
| `batted_first` | string | Side batting first |
| `first_innings_runs` | integer | Runs, first innings |
| `first_innings_wickets` | integer | Wickets, first innings |
| `first_innings_overs` | string | Overs, first innings |
| `second_innings_runs` | integer | Runs, second innings |
| `second_innings_wickets` | integer | Wickets, second innings |
| `second_innings_overs` | string | Overs, second innings |
| `winner` | string | Winning side |
| `result` | string | runs, wickets, super over, tie or no result |
| `margin` | integer | Margin in runs or wickets |
| `rain_adjusted` | boolean | True if the target was adjusted for rain |
| `super_over` | boolean | True if a super over was played |
| `player_of_the_match` | string | Player of the match |

## finals

Every final: sides, totals, margin, ground.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `champion` | string | Winner of the final |
| `runner_up` | string | Loser of the final |
| `first_innings_runs` | integer | Runs, first innings |
| `second_innings_runs` | integer | Runs, second innings |
| `result` | string | runs, wickets, super over, tie or no result |
| `margin` | integer | Margin in runs or wickets |
| `ground` | string | Ground (latest name) |
| `city` | string | City |
| `date` | string | Date of the match |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## players

Every player: names, seasons, matches, wins, number of franchises.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `scorecard_name` | string | Name as printed on scorecards |
| `first_season` | integer | First season counted |
| `last_season` | integer | Last season counted |
| `matches` | integer | Matches |
| `won` | integer | Matches or chases won |
| `teams` | integer | Number of franchises |
| `finals_won` | integer | Finals won while playing in them |
| `player_of_the_match_awards` | integer | Player-of-the-match awards |

## career-batting

Career batting of every player.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `matches` | integer | Matches |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `not_outs` | integer | Innings not out |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `average` | number | Runs per dismissal (batting), runs per wicket (bowling) |
| `strike_rate` | number | Runs per 100 balls faced |
| `fifties` | integer | Scores from 50 to 99 |
| `hundreds` | integer | Scores of 100 or more |
| `ducks` | integer | Times out for 0 |
| `fours` | integer | Fours |
| `sixes` | integer | Sixes |
| `dot_balls` | integer | Balls without a run |
| `highest_score` | integer | Highest score |
| `high_score_not_out` | boolean | True if the highest score was not out |

## career-bowling

Career bowling of every player who bowled.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `matches` | integer | Matches |
| `spells` | integer | Innings bowled |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `maidens` | integer | Maiden overs |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |
| `wickets` | integer | Wickets |
| `average` | number | Runs per dismissal (batting), runs per wicket (bowling) |
| `economy` | number | Runs conceded per over |
| `balls_per_wicket` | number | Legal balls per wicket |
| `dot_balls` | integer | Balls without a run |
| `wides` | integer | Wides |
| `no_balls` | integer | No-balls |
| `best_wickets` | integer | Wickets of the best figures |
| `best_runs` | integer | Runs of the best figures |
| `four_wicket_hauls` | integer | Matches with exactly four wickets |
| `five_wicket_hauls` | integer | Matches with five wickets or more |

## season-batting

Batting of every player in every season.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `matches` | integer | Matches |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `not_outs` | integer | Innings not out |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `average` | number | Runs per dismissal (batting), runs per wicket (bowling) |
| `strike_rate` | number | Runs per 100 balls faced |
| `fifties` | integer | Scores from 50 to 99 |
| `hundreds` | integer | Scores of 100 or more |
| `ducks` | integer | Times out for 0 |
| `fours` | integer | Fours |
| `sixes` | integer | Sixes |
| `dot_balls` | integer | Balls without a run |
| `highest_score` | integer | Highest score |
| `high_score_not_out` | boolean | True if the highest score was not out |

## season-bowling

Bowling of every player in every season.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `matches` | integer | Matches |
| `spells` | integer | Innings bowled |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `maidens` | integer | Maiden overs |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |
| `wickets` | integer | Wickets |
| `average` | number | Runs per dismissal (batting), runs per wicket (bowling) |
| `economy` | number | Runs conceded per over |
| `balls_per_wicket` | number | Legal balls per wicket |
| `dot_balls` | integer | Balls without a run |
| `wides` | integer | Wides |
| `no_balls` | integer | No-balls |
| `best_wickets` | integer | Wickets of the best figures |
| `best_runs` | integer | Runs of the best figures |
| `four_wicket_hauls` | integer | Matches with exactly four wickets |
| `five_wicket_hauls` | integer | Matches with five wickets or more |

## fielding

Catches, stumpings and run-outs by season (season 0 = career).

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `matches` | integer | Matches |
| `catches` | integer | Catches, not as a substitute |
| `stumpings` | integer | Stumpings |
| `run_outs` | integer | Run-outs in which the player took part |

## batting-by-phase

Career batting in powerplay, middle and death overs, 30 balls or more in the phase.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `phase` | string | powerplay (overs 1-6), middle (7-15), death (16-20) |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `runs` | integer | Runs |
| `times_out` | integer | Dismissals |
| `strike_rate` | number | Runs per 100 balls faced |
| `fours` | integer | Fours |
| `sixes` | integer | Sixes |
| `dot_balls` | integer | Balls without a run |

## bowling-by-phase

Career bowling in powerplay, middle and death overs, 30 balls or more in the phase.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `phase` | string | powerplay (overs 1-6), middle (7-15), death (16-20) |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |
| `wickets` | integer | Wickets |
| `economy` | number | Runs conceded per over |
| `dot_balls` | integer | Balls without a run |

## batting-by-opponent

Career batting of every player against every franchise.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `opponent` | string | Opposing franchise |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `times_out` | integer | Dismissals |
| `strike_rate` | number | Runs per 100 balls faced |
| `highest_score` | integer | Highest score |
| `sixes` | integer | Sixes |

## bowling-by-opponent

Career bowling of every player against every franchise.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `opponent` | string | Opposing franchise |
| `spells` | integer | Innings bowled |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |
| `wickets` | integer | Wickets |
| `economy` | number | Runs conceded per over |

## batting-by-position

Career batting of every player at each place in the order.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `position` | integer | Place in the league table, or in the batting order |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `times_out` | integer | Dismissals |
| `strike_rate` | number | Runs per 100 balls faced |
| `highest_score` | integer | Highest score |

## batting-by-venue

Career batting of every player at each ground, three innings or more.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `ground` | string | Ground (latest name) |
| `city` | string | City |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `times_out` | integer | Dismissals |
| `strike_rate` | number | Runs per 100 balls faced |
| `highest_score` | integer | Highest score |

## chasing-and-setting

Career batting split between first innings and chases.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `situation` | string | batting first or chasing |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `times_out` | integer | Dismissals |
| `strike_rate` | number | Runs per 100 balls faced |

## dismissals

How every batter has been dismissed.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `how_out` | string | Kind of dismissal |
| `times` | integer | Number of times |

## wicket-types

The kinds of wicket of every bowler.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `kind` | string | Kind of wicket |
| `wickets` | integer | Wickets |

## duels

Batter against bowler, every pair with 12 balls or more between them.

| column | type | meaning |
|---|---|---|
| `batter` | string | Batter |
| `batter_slug` | string | Address of the batter on cricketnightly.com/players/ |
| `bowler` | string | Bowler |
| `bowler_slug` | string | Address of the bowler on cricketnightly.com/players/ |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `runs` | integer | Runs |
| `dismissals` | integer | Times the bowler dismissed the batter |
| `strike_rate` | number | Runs per 100 balls faced |
| `average` | number | Runs per dismissal (batting), runs per wicket (bowling) |
| `dot_balls` | integer | Balls without a run |
| `fours` | integer | Fours |
| `sixes` | integer | Sixes |
| `first_season` | integer | First season counted |
| `last_season` | integer | Last season counted |

## player-of-the-match

Every player-of-the-match award.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `date` | string | Date of the match |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `team` | string | Franchise (latest name) |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## hundreds

Every hundred.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `runs` | integer | Runs |
| `not_out` | boolean | True if not out |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `fours` | integer | Fours |
| `sixes` | integer | Sixes |
| `team` | string | Franchise (latest name) |
| `opponent` | string | Opposing franchise |
| `won` | boolean | Matches or chases won |
| `date` | string | Date of the match |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## four-wicket-hauls

Every haul of four wickets or more.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `wickets` | integer | Wickets |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `dot_balls` | integer | Balls without a run |
| `team` | string | Franchise (latest name) |
| `opponent` | string | Opposing franchise |
| `won` | boolean | Matches or chases won |
| `date` | string | Date of the match |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## fastest-fifties

Every fifty with the balls it took to reach 50.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `balls_to_mark` | integer | Balls faced to reach the mark |
| `final_score` | integer | Score at the end of the innings |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `team` | string | Franchise (latest name) |
| `opponent` | string | Opposing franchise |
| `date` | string | Date of the match |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## fastest-hundreds

Every hundred with the balls it took to reach 100.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `balls_to_mark` | integer | Balls faced to reach the mark |
| `final_score` | integer | Score at the end of the innings |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `team` | string | Franchise (latest name) |
| `opponent` | string | Opposing franchise |
| `date` | string | Date of the match |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## partnerships

Every stand of 50 or more.

| column | type | meaning |
|---|---|---|
| `player_a` | string | First batter of the pair |
| `player_b` | string | Second batter of the pair |
| `wicket` | integer | Wicket of the stand, 1 = opening |
| `runs` | integer | Runs |
| `balls` | integer | Balls: faced (no wides) for batters, legal for bowlers |
| `team` | string | Franchise (latest name) |
| `opponent` | string | Opposing franchise |
| `date` | string | Date of the match |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## batting-pairs

Runs added together by every pair with five stands or more.

| column | type | meaning |
|---|---|---|
| `player_a` | string | First batter of the pair |
| `player_b` | string | Second batter of the pair |
| `stands` | integer | Stands together |
| `runs` | integer | Runs |
| `runs_per_stand` | number | Average stand |
| `best_stand` | integer | Best stand |
| `stands_of_50` | integer | Stands of 50 or more |

## team-seasons

Every franchise in every season: results, scoring rate with bat and ball.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `team` | string | Franchise (latest name) |
| `team_slug` | string | Address of the franchise on cricketnightly.com/clubs/ |
| `matches` | integer | Matches |
| `won` | integer | Matches or chases won |
| `lost` | integer | Matches lost |
| `runs_scored` | integer | Runs scored |
| `runs_per_over` | number | Runs per six legal balls, extras included |
| `wickets_lost` | integer | Wickets lost |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |
| `runs_conceded_per_over` | number | Runs conceded per over, extras included |
| `wickets_taken` | integer | Wickets taken, run-outs included |

## head-to-head

Every pair of franchises: matches, wins each, playoff meetings.

| column | type | meaning |
|---|---|---|
| `team_a` | string | First side |
| `team_b` | string | Second side |
| `matches` | integer | Matches |
| `team_a_won` | integer | Wins of team A |
| `team_b_won` | integer | Wins of team B |
| `playoff_matches` | integer | Meetings in playoffs and finals |
| `first_season` | integer | First season counted |
| `last_season` | integer | Last season counted |

## team-phases

Every franchise by season and phase, batting and bowling.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `team` | string | Franchise (latest name) |
| `discipline` | string | batting or bowling |
| `phase` | string | powerplay (overs 1-6), middle (7-15), death (16-20) |
| `runs` | integer | Runs |
| `wickets` | integer | Wickets |
| `runs_per_over` | number | Runs per six legal balls, extras included |

## team-venues

Every franchise at every ground.

| column | type | meaning |
|---|---|---|
| `team` | string | Franchise (latest name) |
| `ground` | string | Ground (latest name) |
| `city` | string | City |
| `matches` | integer | Matches |
| `won` | integer | Matches or chases won |
| `lost` | integer | Matches lost |

## team-toss

Every franchise and the toss: what it chose and how it ended.

| column | type | meaning |
|---|---|---|
| `team` | string | Franchise (latest name) |
| `toss` | string | Toss won or lost, and the choice |
| `matches` | integer | Matches |
| `won` | integer | Matches or chases won |
| `lost` | integer | Matches lost |

## venues

Every ground: matches, average scores, share of chases won, highest total.

| column | type | meaning |
|---|---|---|
| `ground` | string | Ground (latest name) |
| `venue_slug` | string | Address of the ground on cricketnightly.com/grounds/ |
| `city` | string | City |
| `country` | string | Country |
| `first_season` | integer | First season counted |
| `last_season` | integer | Last season counted |
| `matches` | integer | Matches |
| `average_first_innings` | number | Average first innings, full matches |
| `average_second_innings` | number | Average second innings, full matches |
| `decided` | integer | Matches with a winner |
| `won_by_chasing` | integer | Matches won by the side batting second |
| `highest_total` | integer | Highest total of a side |

## venue-seasons

Every ground season by season.

| column | type | meaning |
|---|---|---|
| `ground` | string | Ground (latest name) |
| `city` | string | City |
| `season` | integer | IPL season, calendar year (0 = career) |
| `matches` | integer | Matches |
| `average_first_innings` | number | Average first innings, full matches |
| `average_second_innings` | number | Average second innings, full matches |
| `decided` | integer | Matches with a winner |
| `won_by_chasing` | integer | Matches won by the side batting second |
| `highest_total` | integer | Highest total of a side |

## venue-phases

Scoring rate and wickets by phase at every ground.

| column | type | meaning |
|---|---|---|
| `ground` | string | Ground (latest name) |
| `city` | string | City |
| `phase` | string | powerplay (overs 1-6), middle (7-15), death (16-20) |
| `runs` | integer | Runs |
| `wickets` | integer | Wickets |
| `runs_per_over` | number | Runs per six legal balls, extras included |
| `balls_per_wicket` | number | Legal balls per wicket |

## over-profile

What each of the 20 overs is worth, season by season.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `over_number` | integer | Over, 1 to 20 |
| `runs` | integer | Runs |
| `wickets` | integer | Wickets |
| `sixes` | integer | Sixes |
| `runs_per_over` | number | Runs per six legal balls, extras included |

## phase-seasons

Scoring rate and wickets by phase in every season.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `phase` | string | powerplay (overs 1-6), middle (7-15), death (16-20) |
| `runs` | integer | Runs |
| `wickets` | integer | Wickets |
| `runs_per_over` | number | Runs per six legal balls, extras included |
| `sixes` | integer | Sixes |

## toss-seasons

The toss in every season: the choice and the result.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `toss_decision` | string | bat or field |
| `matches` | integer | Matches |
| `won_by_toss_winner` | integer | Matches won by the side that won the toss |
| `decided` | integer | Matches with a winner |

## chase-by-target

Chases won by size of target, full matches only.

| column | type | meaning |
|---|---|---|
| `target_from` | integer | Smallest target of the band |
| `target_to` | integer | Largest target of the band |
| `chases` | integer | Chases |
| `won` | integer | Matches or chases won |

## powerplay-wickets

Total and result by wickets lost in the powerplay.

| column | type | meaning |
|---|---|---|
| `wickets_lost` | integer | Wickets lost |
| `innings` | integer | Innings batted, or 1 or 2 for the innings of the match |
| `cases` | integer | Innings counted |
| `average_total` | number | Average total |
| `won` | integer | Matches or chases won |

## dismissal-seasons

How wickets fell in every season.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `kind` | string | Kind of wicket |
| `wickets` | integer | Wickets |

## extras

Wides, no-balls, byes and leg-byes by season and bowling side.

| column | type | meaning |
|---|---|---|
| `season` | integer | IPL season, calendar year (0 = career) |
| `team` | string | Franchise (latest name) |
| `wides` | integer | Wides |
| `no_balls` | integer | No-balls |
| `byes` | integer | Byes |
| `leg_byes` | integer | Leg-byes |
| `runs_conceded` | integer | Runs conceded (byes and leg-byes not charged to the bowler) |

## rare-nights

How often the rarest feats have happened.

| column | type | meaning |
|---|---|---|
| `feat` | string | The feat |
| `times` | integer | Number of times |
| `out_of` | integer | Matches or innings in which it could have happened |
| `seasons` | string | Seasons in which it happened |
| `latest` | string | Latest author |
| `latest_season` | integer | Season of the latest case |
| `match_slug` | string | Address of the match on cricketnightly.com/matches/ |

## milestones

Round numbers within reach next season at the recent pace of each player.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `team` | string | Franchise (latest name) |
| `measure` | string | What is counted |
| `now` | integer | Count today |
| `target` | integer | Round number |
| `missing` | integer | Distance from the round number |
| `recent_pace_per_match` | number | Pace of the last two seasons played |
| `matches_needed` | integer | Matches needed at that pace |
| `would_be_first` | boolean | True if nobody has reached it |

## squads

Squads for the coming season, as far as announced.

| column | type | meaning |
|---|---|---|
| `team` | string | Franchise (latest name) |
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `came_by` | string | How the player joined the squad |
| `captain` | boolean | True for the captain |

## similar-players

The five most similar records of every batter or bowler with 300 balls or more.

| column | type | meaning |
|---|---|---|
| `player` | string | Player, the name in common use |
| `player_slug` | string | Address of the player on cricketnightly.com/players/ |
| `discipline` | string | batting or bowling |
| `rank` | integer | Rank, 1 = most similar |
| `similar_player` | string | Similar player |
| `similar_player_slug` | string | Address of the similar player on cricketnightly.com/players/ |
| `similarity` | number | Similarity from 0 to 100 (100 = identical record) |
