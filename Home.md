## How does it work?

[This repository](https://github.com/rob006-software/flarum-translations) contains [configuration](https://github.com/rob006-software/flarum-translations/tree/master/config) and [raw translations data](https://github.com/rob006-software/flarum-translations/tree/master/translations). Translation data is fetched by [Weblate](https://weblate.rob006.net/) instance and displayed in a nice and convenient GUI. All translations made by Weblate are then exported back to the repository, so all translations are always kept publicly in this repository. 

In addition, there is a [simple script](https://github.com/rob006-software/flarum-translations-builder) which automates some tasks:
1. Fetches new translation strings from extensions - this automatically detects new strings for translate and changes of existing translations.
2. Exports data from this repository to language pack extensions. In this way translations made by Weblate may be exported to any extension and be installed and used in Flarum. [Polish language pack](https://github.com/rob006-software/flarum-lang-polish) may be an example.

## How long does it take for the text translated in Weblate to appear in the language pack?

It is two-step process:

1. First Weblate needs to commit translations to [main repository](https://github.com/rob006-software/flarum-translations). In order to reduce number of commits, Weblate delays actual commit for about an hour. If you're language pack maintainer, you can force commit immediately using Manage -> Commit option in component summary ([screen](https://i.rob006.net/a5ff9449.png)).
2. In second step translations are exported from main repository to particular language pack. This is handled by cron job run every 10 minutes. So at worst case it can take up to 10 minutes to update language pack after Weblate commits changes to main repository.

**TL;DR**: It should take no more than 70 minutes, but as a language pack maintainer you can easily reduce this time to less than 10 minutes.

> Note that this will export translations to branch, so `composer update me/my-language-pack` may not install these latest changes (by default Composer installs only stable releases from tags). You may need use something like `composer requite me/my-language-pack:dev-master` in order to force installing version from branch, or create a tag (you can only do this as a owner of language pack repository).

## How to add missing language?

If you're maintainer of existing language pack and want to use Weblate, [[follow these instructions|How-to-start]] to setup Weblate integration with your package. If you don't have your own language pack, you should probably [search for existing one](https://packagist.org/?query=flarum) and contact with maintainer - it is better to join forces to create one complete language pack that create multiple concurrent packages. But if this fails, you may need to create your own language pack.

## How to add missing extension?

Extensions are detected by bot every 6 hours. If you notice that some extensions is missing, check list of [pending pull requests](https://github.com/rob006-software/flarum-translations/pulls?q=label%3Aext-pending) - in order avoid adding every single personal fork registered on Packagist, extensions are added after exceeding the threshold for the number of installations (or after announcing on [Discuss](https://discuss.flarum.org/t/extensions)). If you want to use and translate pending extension, add a comment in respective pull request, this will speed up the process. If there is no pull request for this extensions, [create an issue](https://github.com/rob006-software/flarum-translations/issues/new) about - there may be some technical nuances that may prevent automatic detection by bot. Note that only last two releases of Flarum are supported, so if extension is not compatible with recent version of Flarum, it will not be added to this repository.

## I'm a language pack maintainer - why should I bother this project?

1. Because it is easier to translate using Weblate GUI than editing YAML directly. You will have easy access to source string, and some additional information, like similar translations in other places ([screen](https://i.rob006.net/e2f447a5.png)). Zen mode will allow for fast translation without unnecessary distractions ([screen](https://i.rob006.net/df3c0aae.png)).
2. Weblate has automatic checks that detect basic inconsistencies between source and translation ([screen](https://i.rob006.net/b195cac3.png)).
3. Weblate features: comments, screens, suggestions, voting, summaries, advanced searching, and [many more](https://weblate.org/features/).
4. Engage the community - translating using Weblate GUI is much easier than editing file via GitHub. Some issues or missing translations can be fixed directly by users - less work for you ;).
5. No need to monitor extensions for new strings or translations changes. New strings for translation will be automatically detected and you will get an email notification about new things to translate. If the original string was changed, it will be marked as "Needs editing" with change diff, which should help you adjust your translation ([screen](https://i.rob006.net/df37cf25.png)). Even less work four you! :)
6. Badges for indicating the status of translation ([screen](https://i.rob006.net/eb7a2b18.png)).
7. Helper command for generating releases for language pack. It generates changelog entry, publishes release (following semver) on GitHub and generates an announcement for forum discussion. See example for Polish language pack: [template](https://github.com/rob006-software/flarum-translations-builder/blob/master/components/release/PolishReleaseGenerator.php), [changelog](https://github.com/rob006-software/flarum-lang-polish/blob/master/CHANGELOG.md), [release](https://github.com/rob006-software/flarum-lang-polish/releases), and [discussion on the forum](https://discuss.flarum.org/d/18134-polish-language-pack/58).
8. Simple summary with list of extensions ordered by number of monthly installs - it should help to decide which extensions are the most popular and should be translated first ([example for Polish](https://rob006-software.github.io/flarum-translations/status/pl.html)).

## Why my translations made through Weblate are not recognized by GitHub as mine?

GitHub recognizes commit ownership based on email address specified in commit. Each commit has name and email of commit author, and translations made through Weblate will generate commits with name and email you specified during registration at https://weblate.rob006.net/. You can change them in [account settings](https://weblate.rob006.net/accounts/profile/#account) to match email used in GitHub. But since GitHub allows to associate multiple email addresses with your account, it may be easier to add additional email address to your GitHub account. You can do this in [email settings](https://github.com/settings/emails) section of your GitHub account settings.


***

If you have any additional questions, please open a [new issue](https://github.com/rob006-software/flarum-translations/issues/new) or [ask on Forum](https://discuss.flarum.org/d/20807-simplify-translation-process-with-weblate).