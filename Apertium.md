# Apertium APY

## Description

Apertium is a free/open-source machine translation plateform. It proposes a online translation tool which is linked to their API.
The API called Apertium APY uses **rule-based machine translation** to perform the translation. By rely on the free/open-source nature of the project, they can use help from the community to gather new data of translation. It gives the possibility for the user to **add new language pair** (e.g. French-English). With this process the machine translation can operate directly between two language instead of passing by an intermediate language (e.g. French-English-Latvian) which in fine gives more accurate translation.
It proposed to install the APY directly in your local project via Python.

## Choice

For the sake of the present project, we decided to not select this API. Although the translation looks to work properly, it does not include latvian translation by now. Since this project is aimed to be presented in Latvia, it would be innapropriate to use it. Moreover, it seems that the project Apertium especially propose language-pair whith spanish language. Thus it would means that the use of intermediate language would be used in most cases