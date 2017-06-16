1. run `mvn gettext:merge`
2. create `po` per language (if it doesn't exist yet): `msginit -i keys.pot -o de.po` (for German)
3. translate (e.g. with poedit)
4. generate properties: `mvn gettext:dist`
5. create a pull request containing the `.po` and `.properties`