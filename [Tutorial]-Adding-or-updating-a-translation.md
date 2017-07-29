*This tutorial is meant for both developers and non-developers*

## Add a new translation

MellowPlayer translations are hosted on transifex: https://www.transifex.com/colinduquesnoy/mellowplayer/

- Create an account at transifex
- Go to the project's homepage and click on the "Join the team" button
- If the language you want to work on does not exists yet, send us a language request. Once the request has been accepted, a new translation file for the requested language will be created automatically by transifex.
- To actually start translating, go to the project's home page on transifex and click on the translate button. This will open the translator tool where you can choose the resource and the language you want to work on.


## Update translations

This section is intended for project owner as reminder.

- tx pull -a
- cmake -DUPDATE_TRANSLATIONS=ON
- commit + push

#### [[Next: Adding a new music streaming service >>|[Tutorial]-Adding-a-new-music-streaming-service]]