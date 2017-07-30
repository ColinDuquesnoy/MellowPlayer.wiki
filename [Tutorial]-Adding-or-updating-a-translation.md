*This tutorial is meant for both developers and non-developers*

## Adding a new translation

MellowPlayer translations are hosted on transifex: https://www.transifex.com/colinduquesnoy/mellowplayer/

- Create an account at transifex
- Go to the project's homepage and click on the "Join the team" button
- If the language you want to work on does not exists yet, send us a language request. Once the request has been accepted, a new translation file for the requested language will be created automatically by transifex. Please choose the simplified language version (e.g. prefer ``de`` to ``de_DE``) unless there is a good reason to use the country specific locale.
- To actually start translating, go to the project's home page on transifex and click on the translate button. This will open the translator tool where you can choose the resource and the language you want to work on.
- When you've finished with your translations, let us know by dropping a comment in the [forum](https://www.transifex.com/colinduquesnoy/teams/59776/discussions/17913/)

![Choose language to translate](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/develop/docs/_static/ChooseLanguage.png)

![Click on translate](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/develop/docs/_static/Click%20on%20translate.png)

![Transifex editor](https://raw.githubusercontent.com/ColinDuquesnoy/MellowPlayer/develop/docs/_static/StartTranslating.png)


## Update translations

This section is reminder for the project owner, contributors do need to run the below steps.

### Update translation source

``src/MellowPlayer_en.ts`` is the source for all translations. 

Update procedure:

1. run cmake with ``-DUPDATE_TRANSLATIONS=ON``
2. push source to transifex will update all translations: ``tx push -s``

### Integrate translations from contributors from transifex

The work made by contributors on transifex needs to be pulled into the github repo.

Pull procedure:

1. ``tx pull -a``
2. build MellowPlayer to generate qm files
3. push to github

#### [[Next: Adding a new music streaming service >>|[Tutorial]-Adding-a-new-music-streaming-service]]