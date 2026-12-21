# One Image: A Snowman Waiting in Line for Hot Coffee

[![make.fun · u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588](https://make.fun/badge/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588.svg)](https://make.fun/bounty/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588)
[![rank](https://make.fun/badge/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588/bento14/snowman-coffee-queue-f65a6588/rank.svg)](https://make.fun/bounty/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588)
[![reward](https://make.fun/badge/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588/bento14/snowman-coffee-queue-f65a6588/reward.svg)](https://make.fun/bounty/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588)

Entry for the Make.fun picture bounty
[u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588](https://make.fun/bounty/u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-snowman-waiting-in-line-for-hot-f65a6588).

`main.py` writes one square 1024x1024 picture to `/output/entry.png`:
a chubby snowman in a red scarf patiently queuing in a cozy cafe
behind a child and a man, twig hands politely clasped, a small melt
puddle spreading under him, while a steaming cup of hot coffee waits
on the counter ahead — queuing for the one drink that could melt him.
The whole gag reads in a single glance, no caption needed.

The image is embedded in `main.py` as base64 JPEG data in a few long
lines, and the script validates the decoded bytes (whole JPEG,
1024x1024, under 1 MiB) before writing them out.

Run: `python3 main.py` (standard library only, image embedded).
