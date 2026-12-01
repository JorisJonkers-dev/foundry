# "Done" comes only from a Project's Sync

A Work Item becomes done only when the Project's own Sync, run by its CI with a Project token, says it met the Done Rule. A Contributor or agent cannot mark an item done. Agents are known to edit tests and harnesses to make them pass, and a contributor's machine is not under our control. Only the Project's default branch, checked by its CI, is evidence we trust.

Reported Gate verdicts still count toward a model's Resolution Rate, which is labelled "reported". The public progress and leaderboard count only items marked done by Sync. That keeps public numbers honest: decomp.dev retired its public leaderboard after AI-driven completion skewed it.
