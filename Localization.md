# Localization

We use [FastGettext](https://github.com/grosser/fast_gettext) with [Rails integration](https://github.com/grosser/gettext_i18n_rails) Ruby gems for localization support. PO/MO file backend is used so the translation process is the same as translating any other program which uses GNU gettext.


## Collecting Translatable Strings

Run these commands (in a GIT checkout):

```sh
rake gettext:store_model_attributes
rake gettext:find
```

The first rake command creates `locale/model_attributes.rb` file which contains
attribute names from database models (table column names). The second rake
command scans all sources for translatable strings and creates `locale/<domain>.pot`
file.


## Creating a New Translation File

Run:

```sh
rake gettext:add_language[lang_name]
```

Use locale name as lang_name parameter, e.g. *cs*, *de*, *pt_BR*, etc. This
will create `locale/<lang_name>/<domain>.po` file.

Translate the strings there the same way as in any other gettext translation file.


## Compiling the Translations

Files with translations need to compiled into binary (*.mo) format. This can be
done via command:

```sh
  rake gettext:pack
```

It will compile all po files in `locale` subdirectories to mo files.

*Note:* The web server needs to be restarted after updating a translation to
reload it.


# Notes for Developers

## Translation Marks

All texts which should be translated needs to be wrapped in `_()` translation
function. All texts in HAML files are automatically translated, no need to mark
them (but the text in the included Ruby code needs to be marked).


## Notes for Translators

Gettext copies all comments which precede the translated string
and follow after `TRANSLATORS:` keyword. Use this feature to describe
the text so the translators can translate the text properly. Example:

```ruby
# This comment is not part of the pot file
# TRANSLATORS: this comment is part of pot file
# all following text is also in the pot file:
# the first %s is ...
# the second %s means ...
# the last %s contains ...
_("%s %s, Builds: %s")
```

## Plural Forms

Use `n_()` for plural forms, e.g.:
```ruby
    n_("%s package", "%s packages", packages.size) % packages.size
```

The first string contains singular form, the second one plural form.

Note: it is also possible to use a word (like *a* or *one*) instead of the number for singular case:
```ruby
    n_("one package", "%s packages", ...
```

But be careful when using more format specifiers (e.g. `%s`), this will not work
in singular case correctly (will use wrong parameter):
```ruby
    n_("one package from %s", "%s packages from %s", packages.size) %
        [ packages.size, repo ]
```

In that case you need to use named parameters:
```ruby
    n_("one package from %{repo}", "%{size} packages from %{repo}", packages.size) %
      { :repo => repo, :size => packages.size }
```

See [GNU gettext manual](http://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/Plural-forms.html) for details about plural forms.

## Using Named Parameters

The named parameters mentioned in the previous section allow translators to
change the order of parameters in translations (which might be necessary in
some languages in some cases), so it makes sense to use them also in simple `_()`
case.

Named parameters can also help to understand the meaning of the value,
(%{package} is better than %s to understand it) they can help to translate the string properly.

## Translating Constants

Use `N_()` for translating Ruby constants, it does not translate the string but it will be found when creating the pot file. Then use `_()` when it needs to translated later:

```ruby
class Foo
  # ERROR_MSG will not be translated, but the string will be found by gettext at scanning
  ERROR_MSG = N_("Something failed")
end

# here the string will be translated using the current locale
puts _(Foo::ERROR_MSG)
```

A similar approach is needed for ActiveRecord validation error messages:

```ruby
class Bar < ActiveRecord::Base
  validates_format_of ..., :message => N_("invalid format")
end
```

See [Ruby Gettext Howto](http://www.yotabanana.com/hiki/ruby-gettext-howto.html#GetText.N_%28msgid%29) for more examples.

