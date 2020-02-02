## How does it work?

[This repository](https://github.com/rob006-software/flarum-translations) contains [configuration](https://github.com/rob006-software/flarum-translations/tree/master/config) and [raw translations data](https://github.com/rob006-software/flarum-translations/tree/master/translations). Translation data is fetched by [Weblate](https://weblate.rob006.net/) instance and displayed in a nice and convenient GUI. All translations made by Weblate are then exported back to the repository, so all translations are always kept publicly in this repository. 

In addition, there is a [simple script](https://github.com/rob006-software/flarum-translations-builder) which automates some tasks:
1. Fetches new translation strings from extensions - this automatically detects new strings for translate and changes of existing translations.
2. Exports data from this repository to language pack extensions. In this way translations made by Weblate may be exported to any extension and be installed and used in Flarum. [Polish language pack](https://github.com/rob006-software/flarum-lang-polish) may be an example.

## How to add missing language/extension?

Currently there are no detailed instructions for that. If you want to maintain language pack using collective, or you noticed that some extension is missing, please open a [new issue](https://github.com/rob006-software/flarum-translations/issues/new) or [ask on Forum](https://discuss.flarum.org/d/20807-simplify-translation-process-with-weblate).

## I'm a language pack maintainer - why should I bother this project?

1. Because it is easier to translate using Weblate GUI than editing YAML directly. You will have easy access to source string, and some additional information, like similar translations in other places ([screen](https://i.rob006.net/e2f447a5.png)). Zend mode will allow for fast translation without unnecessary distractions ([screen](https://i.rob006.net/df3c0aae.png)).
2. Weblate has automatic checks that detect basic inconsistencies between source and translation ([screen](https://i.rob006.net/b195cac3.png)).
3. Weblate features: comments, screens, suggestions, voting, summaries, advanced searching, and [many more](https://weblate.org/features/).
4. Engage the community - translating using Weblate GUI is much easier than editing file via GitHub. Some issues or missing translations can be fixed directly by users - less work for you ;).
5. No need to monitor extensions for new strings or translations changes. New strings for translation will be automatically detected and you will get an email notification about new things to translate. If the original string was changed, it will be marked as "Needs editing" with change diff, which should help you adjust your translation ([screen](https://i.rob006.net/df37cf25.png)). Even less work four you! :)
6. Badges for indicating the status of translation ([screen](https://i.rob006.net/eb7a2b18.png)).
7. Helper command for generating releases for language pack. It generates changelog entry, publishes release (following semver) on GitHub and generates an announcement for forum discussion. See example for Polish language pack: [template](https://github.com/rob006-software/flarum-translations-builder/blob/master/components/release/PolishReleaseGenerator.php), [changelog](https://github.com/rob006-software/flarum-lang-polish/blob/master/CHANGELOG.md), [release](https://github.com/rob006-software/flarum-lang-polish/releases), and [discussion on the forum](https://discuss.flarum.org/d/18134-polish-language-pack/58).
8. Simple summary with list of extensions ordered by number of monthly installs - it should help to decide which extensions are the most popular and should be translated first ([example for Polish](https://github.com/rob006-software/flarum-translations/blob/master/status/pl.md)).


***

If you have any additional questions, please open a [new issue](https://github.com/rob006-software/flarum-translations/issues/new) or [ask on Forum](https://discuss.flarum.org/d/20807-simplify-translation-process-with-weblate).