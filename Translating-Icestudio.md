[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/icestudio-banner.svg)](https://github.com/FPGAwars/icestudio/wiki)

# Introduction

**Icestudio** is available in different languages. Please, help us with the translations. Contributions are very welcome! 😀️

The base language is English. The translations from English to other languages are located in this folder:

* [https://github.com/FPGAwars/icestudio/tree/develop/app/resources/locale](https://github.com/FPGAwars/icestudio/tree/develop/app/resources/locale)  


# Steps to translate

If you want to **translate** into your mother tongue (or update the current translation), follow these steps:

## Get the English texts into the template file

The first step is to get the **latest English text** to be translated. It is done by executing the following command:

```
npm run gettext
```

It will update the file template file: ```app/resources/locale/template.pot```. It contains all the English texts ready for being imported into the [poedit](https://poedit.net/) and translated into your language

## Open the .po file with POEDIT

The **.po files** contains the translations to the different languages. They are located under the corresponding locale folder: `app/resources/locale`. There is one folder per locale. For example, for the spanish language (from spain) the .po file is located in the folder: `app/resources/locale/es_ES`

Use the [POEDIT](https://poedit.net/) to open the .po file

## Update from the POT file

From the **POEDIT**, use the menu option `Translation/Update from POT file...` for merging the updated .pot file into your translations

## Translate the English texts

Using the POEDIT you can easily translate the English texts into your language. Once you are ready save the .po file. You can now emit a **pull request** with your translation

#  Icestudio locale JSON files

What happens with the .po files with the translations? Icestudio does not read the .po files directly. When the Icestudio executable file is created, the .po files are **compiled** into **.json files** (For example, the es_ES.po files is converted into es_ES.json files). These .json files are read by Icestudio during the start up (only the file corresponding to the current selected language)

The compilation from .po to .json can be done by the developers using the command:

```
npm run compiletext
```


----------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
