All about translation.

## Using Transifex

We use [Transifex](https://www.transifex.com/etlegacy/etlegacy/). It is really simple to use, so anyone can start translating and you don't have to worry about learning specific tools to help with translation.

* Get an account
* Join a language team

Localization update are automatically merged into the main code repository, every Friday evening at 20h00 GMT.

## Using POedit

Alternatively, you can use [POedit](https://poedit.net/) to manually localize strings.

Before starting any translation, make sure that you have the most recent translation template:
* Open a terminal
* Execute the `./misc/pot_generator.sh` bash script

Launch POedit:
* Open your target language PO file in `etmain/locale/client/` or `etmain/locale/mod/`.
* Update the string list by going to `Catalog -> Update` from POT file and select `etmain/locale/etlegacy_client.pot` or `etmain/locale/etlegacy_mod.pot` file.

You can then send your localization by opening a Pull Request. See [[How to commit Your Code]].