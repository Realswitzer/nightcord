# nightcord

my bug fix never got merged

kept as a remnant of history, check HEAD~5 for mostly up to date src before user vanished entirely (deleted? whether voluntarily or banned, unsure)

as i write this it was deleted about 10 minutes ago

so around 5:18 PM UTC Thursday, May 28, 2026

nightcord had a tokenlogger (see gist below) and an extremely suspicious module that was just a keylogger, whether it was used for ai as i think it was advertised or was exfiltrating to a server owned by the attackers, who knows

shoutout @imide for the funny pr that blew up
https://github.com/imide

original repo in case this leaves fork network:
nightcordoff/nightcord

https://gist.github.com/Vendicated/bb30cb67878fa682bcee140f56af1531

official (now deleted) reply to gist in RESPONSE.md for sake of keeping this readme short

## amendment

one of the developers (hacktips2) has a repo thats just a poorly made ip logger/basic fingerprinter, then sends that to a discord webhook

https://github.com/HackTips2/4vi

yeah, def trust people like these

along with the seemingly "head" of the project (nightcordoff) self admitting to being a vibe coder who just skidded other peoples scripts, obfuscated them, and had some really lame excuse

you are not a creator, you are not a developer, you are a skiddie who should be treated and respected as such

\*sending evil magicians to accelerate the process of ai-induced lobotomization\*

final thanks to everyone who partook in some tomfoolery and spread the word, whether it be making more prs to waste time, reporting to hopefully help stop nightcord, or the plenty of people who kept morale high by reviewing prs, commenting, and poking fun at them.

maybe at the end of the world, ill be there, submitting another -282k loc bug fix

-sylvy

## amendment 2

listing some other contributors who i feel i have good reason to suspect are in on it

commits are on this repo to reduce likelihood of deletion

other contributors were excluded due to low commits and either likely acted in good faith or vibe coded more slop to add

| user | repo | reason |
| - | - | - |
| supersonic1334 | [supersonic1334/nightcord-fork](https://github.com/supersonic1334/nightcord-fork) | only includes prebuilt binaries, lets not even talk about the gplv3 licensing. suspected to be turbomalware. |
| sayrox106 | [sayrox106/nightcord](https://github.com/sayrox106/nightcord) | while there hasnt been anything super malicious that stands out, it seems fair to say they were compliant given they [literally touched those parts of the code (713e730)](https://github.com/Realswitzer/nightcord/commit/713e73038e978eabd3fdd0e6e081d06876eee2a1). if theyre anything like nightcordoff, then i wouldnt be surprised if its vibe coded though, especially the i18n commit |
| hacktips2 | | large contributor and also has that one repo (see [amendment 1](#amendment)) |
| nightcordoff | | repo owner, seemed to be behind a lot of it. HOWEVER, i propose the theory that hacktips2 created the repo (see [d9cd105](https://github.com/Realswitzer/nightcord/commit/d9cd1053374467d8b2ca792bffa1a7c4bc318c81)), then transfered or swapped primarily to nightcordoff -- this includes in browser due to responding to vens gist and PRs being accepted through that account. there is a clear pattern where hacktips2 stops contributing and nightcordoff takes his place.

there are still more commits than on this repo, sayrox106, and imides forks, which if found, can further confirm these suspicions