# Changelog

## 0.2.0 (public test build)

- Download re-uploaded: INSTALL.cmd now says which version you are installing, which you have and which is newest, and can fetch the newest one for you.
- Open matches score every placing on every map: 1st gets 100, down to 10 for last, spread evenly by the number of players on the map. Equal times share the points, no time scores 0. Consistent 2nds and 3rds now add up ([#3](https://github.com/juiceybgg/VHOLUME-Ranked/issues/3)).
- 1v1 is unchanged: 1 point per map win.
- First to majority in Open ends the match once the leader can no longer be caught.
- A chat line at the start explains the scoring. Map results show the points each player got.

## 0.1.0 (public test build)

First public test build. Still a work in progress. Already played in an 8 player online lobby.

- Ranked matches for a normal lobby: 1v1 or Open, 1 to 9 maps, 1 to 30 minutes a map, main maps, B-sides or both, map bans, first to majority, overtime.
- Only the host needs the mod. Players without it follow the match in chat (coloured lines), the pop-ups and the player boxes, which show places, points, best times and gaps during a map. The map leader keeps the gold best-time line.
- Ratings from 1000 with tiers Bronze to Master; every map counts head to head, first 5 matches count double. Players with the mod carry their own record between hosts.
- Overtime runs end when a player stands still for more than 3 seconds.
- `!skip` vote in chat.
- Installs alongside other mods that use the same installer, including older Shuffle% and GhostView versions.
