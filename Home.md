# Welcome to the PyDepGuard (aka pylock / pylock-dependency-lockfile ) wiki

## [About the name](#top)
Back when Pylock was first started, it was started purely to land a job. It was started to show that I was more than a code jockey and to be quite brutally honest, it sucked. I envisioned it as a replacement for requirements.txt but didn't have the knowledge, capability, or tooling to make that dream a reality.

In 2025, I rebranded it to PyDepGuard (and PyDepGuardNext for the beta builds). I haven't changed the name of the repo on the concern that doing so may break thing for anyone who may legitimately depend on it. This project has grown massively in proportion and yet is still lightning fast. I have learned a lot about open source project management and I'm hoping to continue learning as the days go by. I originally made this to serve myself. Now I want it to serve others.

Since then, this project has grown from merely a Lockfile alternative to full bodied Zero Trust Runtime with Temporal Attestation. Every function that PyDepGuard uses is signed, logged and verified during boot. Its containerization system is whitelist by default with support coming soon for named IPC pipes (airjail dugouts) and pub-sub functionality.

Throughout the wiki, you will see PyDepGuard and PDG used interchangeably.

Thank you for checking this project out. If you have any feature requests, issues, or problems you wish to surface, please drop a ticket [here](https://github.com/nuclear-treestump/pylock-dependency-lockfile/issues). 


#### [Back to Top](#top)