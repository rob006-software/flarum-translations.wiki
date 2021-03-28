Here is a short list of the benefits of using this project for maintaining your language pack. Although most of these are standard features of [Weblate](https://weblate.org/), so all credits go to its [authors](https://github.com/WeblateOrg/weblate/graphs/contributors).

## Web GUI instead of manual editing YAML files

Editing YAML [can be tricky](https://www.arp242.net/yaml-config.html#can-be-hard-to-edit-especially-for-large-files). After moving your language pack to Weblate, you no longer need to edit YAML filed directly. You can use graphical interface available in browser with easy access to source string, and some additional information, like similar translations in other places, which may help to reuse existing translations.

[![screen](https://i.rob006.net/11d07dd1.png)](https://i.rob006.net/11d07dd1.png)

There is also Zen mode which allows for fast translation without unnecessary distractions.

[![screen](https://i.rob006.net/e390a075.png)](https://i.rob006.net/e390a075.png)


## Automatic checks for common bugs

Weblate has automatic checks that detect basic inconsistencies between source and translation. If you forgot trailing stop or you messed up with HTML tags, Weblate will report this. Language pack maintainers can dismiss invalid suggestions, so this is only a suggestion - you can decide yourself if this trailing stop should be in your translation or it is better without it.

[![screen](https://i.rob006.net/b195cac3.png)](https://i.rob006.net/b195cac3.png)

## Automatic detection of new things to translate

Our bot searches for new extensions and releases, and automatically updates list of phrases to translate. You no longer need to monitor all translated extensions to make sure no new phrases were added since you translated them. When extension will add new string or change existing one, you will get email notification and Weblate will mark them as "needing action".

[![screen](https://i.rob006.net/8c778092.png)](https://i.rob006.net/8c778092.png)

If phrase was previously translated and it was changed in extension, Weblate will display nice diff that will help decide what should be changed in translation.

[![screen](https://i.rob006.net/df37cf25.png)](https://i.rob006.net/df37cf25.png)

## Badges with translation status

Weblate provides [several badges](https://weblate.rob006.net/widgets/flarum/) with translation status. In addition to that, bot can generate list of translated extensions directly in `README.md` of language pack - in this way you may easily embed translation status directly in your language pack repository.

[![screen](https://i.rob006.net/039bffed.png)](https://i.rob006.net/039bffed.png)

Project also contains translation status page for each extension. On https://rob006-software.github.io/flarum-translations/ you can find link to detailed translation status for each language (for example https://rob006-software.github.io/flarum-translations/status/pl.html for Polish) - it is list of extensions ordered by number of monthly downloads. It should help to focus on most popular extensions first.

   [![Example of translation status](https://i.rob006.net/27b9a085.png)](https://i.rob006.net/27b9a085.png)

## Engage community

With Weblate anyone can contribute and improve existing translations and translate new extensions. While anyone can also open PR against your repository on GitHub, using Weblate is much easier and intuitive, especially for non-programmers. With some luck the only job of language pack maintainer may be verification of new translations and tagging new releases.

## All Weblate features

Weblate supports comments, screens, suggestions, voting, summaries, advanced searching, and [many more](https://weblate.org/features/).
