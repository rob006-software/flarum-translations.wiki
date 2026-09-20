Here are a few rules you should follow while translating Flarum phrases.

## 1. Placeholders: `{username}`, `{count}`, `{title}`

Anything in curly braces is a slot that Flarum fills in at the last moment - a name, a number, a date,
a link. **Copy every placeholder exactly as it appears in the English text.** Same spelling, same
letters, same braces.

| | |
| --- | --- |
| English | `{username} replied to {title}` |
| ✅ | `{username} hat auf {title} geantwortet` - both kept, order changed to fit the language |
| ❌ | `{Benutzername} hat auf {Titel} geantwortet` - translated, both slots stay empty |
| ❌ | `{username} hat geantwortet` - `{title}` dropped, the reader never learns where |
| ❌ | `Jemand hat auf einen Beitrag geantwortet` - replaced with fixed text, always wrong |

Real examples found in this repository: `{nome utente}` instead of `{username}`, `{周期}` instead of
`{period}`, `{datum}` instead of `{date}`, `10` typed in place of `{max}`, and an invented `{year}`
that Flarum knows nothing about and simply leaves blank.

**You may reorder placeholders**, and you should, whenever your language needs a different word order.

**You cannot inflect them.** `{username}` arrives as a finished, often clickable name and cannot take a
case ending or an article. If your language needs one, rebuild the sentence around it - put the slot
where the base form fits, or use a construction like `Label: {value}`.

**Check what the slot actually contains.** `{time}` and `{ago}` are already words ("3 minutes ago"), so
don't add "ago" yourself. `{discussion}` is usually a link, so don't wrap it in quotes that would end up
inside the link.

---

## 2. Plurals

A phrase with several forms looks like this:

```
{count, plural, one {# comment} other {# comments}}
```

`plural`, `one`, `other`, `few`, `many` and `#` are **machine words** - never translate them. `#` is
where the number appears. Only the text inside the inner braces is yours.

**Use the forms your own language needs, not the two English has.** Polish needs four:

```
{count, plural, one {# komentarz} few {# komentarze} many {# komentarzy} other {# komentarza}}
```

Weblate shows you one input box per form your language needs, so you usually don't have to type the
structure yourself.

Three traps:

- **`other` must always exist.** It is the fallback; without it the phrase fails completely.
- **Never type the digit instead of `#`.** In Russian, Ukrainian, Lithuanian and others, `one` also
  covers 21, 31, 101; in French and Portuguese it also covers 0. A hard-coded `1` then produces
  "Hidden 1 messages" for 21 messages. If you really mean exactly one, Weblate offers a separate
  `= 1` form.
- **Inside a plural, write `#`, never `{count}` again.** Repeating the placeholder makes the phrase
  fail when Flarum sends it in an e-mail, even though it looks fine in the browser.

Languages without plural forms (Chinese, Japanese, Vietnamese, Korean, Thai, Hungarian in this
context, ...) simply fill the one form they are offered. That is correct, not a shortcut.

---

## 3. Apostrophes and quotation marks

**This is the single most common way to break a working phrase.**

A straight apostrophe `'` directly before `{`, `}` or `#` is a machine instruction, not punctuation.
Flarum then prints the placeholder name instead of filling it:

| | |
| --- | --- |
| ❌ | `El permiso debe ser '{everyone}'.` → reader sees **El permiso debe ser {everyone}.** |
| ❌ | `l'{name}` → reader sees **l{name}** |
| ✅ | `El permiso debe ser «{everyone}».` |
| ✅ | `l’{name}` - typographic apostrophe |

So: **use your language's own quotation marks** - `„…”`, `«…»`, `“…”`, `「…」` - and the typographic
apostrophe `’` for elision and possessives. An apostrophe followed by a letter (`It's`, `l'utilisateur`)
is harmless; the problem is only an apostrophe touching `{`, `}` or `#`.

**The exception:** if the English text itself contains `'{{ something }}'`, those apostrophes are doing
a job and must stay. Copy them. Your own quotes can go around them:
`„'{{ login_url }}'”`.

---

## 4. Tags and code

Things like `<a>`, `<b>`, `<strong>`, `<code>`, `<link>`, `<username>` are pieces of the page, not text.

- **Keep every tag, keep them in pairs.** An `<a>` with no `</a>` breaks the layout; a stray `</b>`
  can swallow the rest of the sentence. Translate only what sits between them.
- **Don't rename them** - `<a>` must stay `<a>`, not `<enlace>`.
- **Don't translate what's inside `<code>`.** That is a file name, a setting, a command or an example -
  `<code>config.php</code>`, `<code>vendor/package-name</code>`. It stays as it is.
- **Not every angle bracket is a tag.** Some phrases contain literal examples (`<!DOCTYPE html>`) or
  keyboard shortcuts. Read the surrounding sentence; if it reads as text, treat it as text.

---

## 5. Phrases that say `=> something.like.this`

Some phrases are not text at all - they point at another phrase so that the same word is reused in
several places. If you see `=> core.ref.delete`:

- **To accept it, copy it unchanged** into your translation. Never translate the part after `=>`,
  not even a single word.
- **If the shared word doesn't fit your language in this place**, write a normal translation instead.
  This is common and expected: the same English word often needs a different case, gender or number.
  Polish "Discord" becomes "Discorda" in *Log in with Discord*; a permission name is usually a noun
  ("Moving posts"), not the button's imperative ("Move posts").

Phrases whose key contains `.ref.` are reused in many different screens. Translate those in the most
neutral form you can - it has to work as a button, as a heading and inside a sentence.

---

## 6. Search keywords (gambits)

A few phrases are what users *type* into the search box - keys ending in `.key`, such as `likedBy` or
`sticky`. Translating them changes the search syntax of your language pack, which is fine and intended,
but keep them **one short lowercase word with no spaces**, and keep them consistent with each other.

---

## 7. Style

- **Short.** A button is a button, not a sentence. Buttons are usually imperatives ("Save"), headings
  and permission names are usually nouns.
- **Consistent.** Before you start, read the existing translations of core and of the popular
  extensions in your language. Pick one word per concept - discussion, post, tag, notification - and
  use it everywhere. Decide once whether your language addresses users formally or informally, and
  never mix.
- **Translate the meaning, not the words.** A literal rendering of an English help text is usually
  longer and less clear than a sentence written from scratch.
- **Leave brand names alone** - Flarum, GitHub, Discord, FontAwesome - except where your grammar
  forces an ending.
- **Keep the ending.** If the English ends in `…`, `:` or `.`, so should yours, unless your typography
  says otherwise. The same goes for a leading space.
- **Don't shorten help texts.** Several translations reviewed here dropped the warning, the
  recommended value or half the explanation. If the English paragraph mentions a risk, yours must too.
- **English is sometimes the right answer.** Many languages keep technical terms in English. Leaving a
  term untranslated on purpose is fine; machine-translating it into something nobody says is not.

---

## 8. When the English text changes

Weblate marks such phrases for review. **Re-read the whole English sentence**, not just the changed
words. The usual damage: the new text no longer has the placeholder your old translation still uses,
so the old text now shows an empty gap or a stray `{guest}`. Examples from this repository: a
notification stopped naming the moderator, and dozens of languages kept saying who suspended you -
with a name that is no longer supplied.

If the new sentence means something different, rewrite it. If you are not sure, clear it.

---

## 9. Language variants

Some language packs inherit from another one: `de@formal` from `de`, `es@formal` from `es`,
`sr_Latn` from `sr_Cyrl`. The variant starts as a copy and every change you make there stays.

**Only change what actually differs** - the address form for the formal variants, nothing else. If you
spot a wording improvement, make it in the base language; it then reaches both. Every other override
is an extra phrase that has to be maintained forever, and the two packs slowly become two different
translations of the same forum.

The same applies between Flarum 1.x and 2.x: **translate in 1.x whenever the English phrase exists in
both**, and it is copied to 2.x automatically. Translating the 2.x side first leaves 1.x behind.

---

## 10. Checking your work

Weblate runs its own checks - take its warnings about placeholders and punctuation seriously; they
catch most of the problems above.

For anything with a plural, a nested phrase or several placeholders at once, paste it into the
[ICU message editor](https://format-message.github.io/icu-message-format-for-translators/editor.html).
It renders the phrase with sample values, so you can try `1`, `2`, `5`, `21`, `0` and see the real
sentence your readers will get. If it shows an error or a stray `{name}`, the phrase is broken.

### Before you save

- Every placeholder from the English text is present, spelled identically.
- No straight `'` touching `{`, `}` or `#`.
- Every tag is present and closed; nothing inside `<code>` was translated.
- Plural forms complete for your language, with `#` instead of a typed digit.
- `=> some.key` either copied exactly or replaced by real text.
- The ending punctuation matches the English.
