Currently supported calculator languages are:
* en (English)
* nl (Dutch)

To add another language, follow the following steps:
1. Add "res/i18n/[lang].ini" to examples/calculator/views/resources.list (in alphabetical order);
2. Add A new file "[lang].ini" to examples/calculator/views/res/i18n;
3. Copy "en.ini" and add translations for each section;
4. Add the language to examples/calculator/source/app.d under the section "LANGUAGE CHOICES";
5. Update the "Currently supported calculate languages" list above;
6. Submit a pull request.
