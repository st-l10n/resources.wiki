# Introduction

The general guide for Pontoon can be found in [Mozilla l10n Docs](https://mozilla-l10n.github.io/localizer-documentation/tools/pontoon/).

You can always ask **@Dragon#7316** in Stationeers discord server for any help.
Please [create an issue](https://github.com/st-l10n/resources/issues/new) here so I won't miss it,
sometimes I use discord not very often.


## Initial setup

Initially you should [login](https://st.gortc.io/accounts/discord/login/) via Discord. Pontoon will pick your **email** and it will be **publicly visible** and referenced in translation author list.

![Interface](images/project-home.png)

The main project page is https://st.gortc.io/projects/stationeers/, where you can find all languages and their statuses.
You can select your language and will be on resources page, e.g. for French: https://st.gortc.io/fr/stationeers/

Resources are just sets of translation strings from same context, like _Tips_ or _Reagents_. 

If you select any, you will see the Translation interface. Please refer to original [How To Translate](https://mozilla-l10n.github.io/localizer-documentation/tools/pontoon/translate.html) guide.
 
![Interface](images/translation-interface.png)

## Management

Everybody can make translation suggestions. Each "Language Team" has multiple roles, the _Translators_ can submit and approve translations, and the Managers can change team permissions and edit other settings like team description.

Ask **@Dragon#7316** or _Manager_ to promote you to _Translator_.

## Updates

Each time someone approves translation, the new resource files are generated.
They are automatically posted in unofficial Stationeers L10N Discord Server ([invite](https://discord.gg/brfEDJZ)).
You can extract that archive to `rocketstation_Data/StreamingAssets` to try latest translation file.
To revert, just check the integrity of files in Steam.

![Discord message](images/discord-resources.png)

When game resources updates (beta branch), new untranslated strings are automatically added to the system. This also triggers resource generation in discord.

![Update notification](images/translation-updates.png)