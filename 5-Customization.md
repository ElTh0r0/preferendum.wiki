## Texts and labels
By default **English** and **German** translations are included and one can switch between the available languages in `config/preferendum_features.php` (see [defaultLocale](4-Configuration#defaultlocale)). PREFERendum uses **gettext** for translation and based on the English strings in `resources/locales/default.pot` one can create further translations, which have to be put into a separate sub folder (using ISO code as folder name).

### Help translating
New translations and corrections are highly welcome! You can either fork the source code, make your changes and then create a pull request or you can participate on [translate.codeberg.org](https://translate.codeberg.org/engage/preferendum/).

## Colors
At the top of the CSS stylesheets, you'll find a list of [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/--*) you can change to customize colors and some other layout/design related things.

Since **v0.6.0** you can find a "light" and "dark" section in the stylesheets `css/preferendum.css` and `css/datepicker.css`, in which you can define the used colors for light/dark color theme. The option for the theme toggle is enabled by default and can be disabled by changing [toggleTheme](4-Configuration#toggletheme) to `false`. If disabled and since **v0.8.1**, one can select the [defaultTheme](4-Configuration#defaulttheme).