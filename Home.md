## How does it work?

[This repository](https://github.com/rob006-software/flarum-translations) contains [configuration](https://github.com/rob006-software/flarum-translations/tree/master/config) and [raw translations data](https://github.com/rob006-software/flarum-translations/tree/master/translations). Translation data is fetched by [Weblate](https://weblate.rob006.net/) instance and displayed in a nice and convenient GUI. All translations made by Weblate are then exported back to the repository, so all translations are always kept publicly in this repository. 

In addition, there is a [simple script](https://github.com/rob006-software/flarum-translations-builder) which automates some tasks:
1. Fetches new translation strings from extensions - this automatically detects new strings for translate and changes of existing translations.
2. Exports data from this repository to language pack extensions. In this way translations made by Weblate may be exported to any extension and be installed and used in Flarum. [Polish language pack](https://github.com/rob006-software/flarum-lang-polish) may be an example.

## How to add missing language/extension?

Currently there are no detailed instructions for that. If you want to maintain language pack using collective, or you noticed that some extension is missing, please open a [new issue](https://github.com/rob006-software/flarum-translations/issues/new) or [ask on Forum](https://discuss.flarum.org/d/20807-simplify-translation-process-with-weblate).


***

If you have any additional questions, please open a [new issue](https://github.com/rob006-software/flarum-translations/issues/new) or [ask on Forum](https://discuss.flarum.org/d/20807-simplify-translation-process-with-weblate).