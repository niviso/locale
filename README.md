# Locale
Locale is a set of simple functions that help you with locales within a typescript project.

## Pros
- No need to add i18n and do setup
- High preformance algorithms
- Small size

## Installation
- Add package to your project
- Adjust settings in settings.ts as needed.

## Adding new languages
- Go to settings.ts
- Add new locale under locales

## How to use
Locale follows i18n basic useage in how to write out text strings:
- ```import {t} from "../locale";```in your component.
- ```{t("prompt.wipe_data.erase")} ``` where you want your text.

