# This project purpose is to authentically reproduce the Publication of the Hebrew Bible (1866) as was done by Meir (Max) Letteris
ספר תורה, נביאים וכתובים : מדויק היטב על פי המסורה <br>
Sefer Torah Neviʼim u-Khetuvim : meduyaḳ heṭev ʻal pi ha-Masorah<br>
הוגה בעיון נמרץ על ידי מאיר הלוי לעטעריס. לעטעריס.  <br>

[The Letteris Bible](https://en.wikipedia.org/wiki/Max_Letteris#The_Letteris_Bible)

## Html files of Project
[Html file of project](http://geulah.org.il/HaTanach)
## Working notes
### Please edit only the individual books.
 The full text is overwritten by the individual books.
### Letteris comments 
"Mesora" are in a separate file [Comments_full.csv](https://github.com/benemanuel/letteris/blob/master/Comments_full.csv)<br>
this file lists book,chap,verse,word number in verse,word

### Editors comments
are in a separate file [Editornotes_utf8.utf8_txt](https://github.com/benemanuel/letteris/blob/master/Editornotes_utf8.utf8_txt)<br>
 In some fonts Holam Hasher merges with the Shin dot, in words such as חֹשֶׁךְ or with the Sin dot, as in שֹׂבַע (These dots may or may not appear merged on your screen, as that depends on your device's Hebrew font.) The Lettris does not have these "double dots" and the Holam isn't printed AT ALL in these cases.<br>
## פ & ס
To differentiate between פ & ס when used as paragraph definitions and those which are actual vocalized letters, the following has been implemented.<br>
* &#x05F2 ײ as פ (double yud as open paragraph)
* &#x05F1 ױ as ס (vav yud as closed paragraph)
* &#x05F0 װ as book separator

# Resources used:
See scans of different prints of the Letteris Bible in [Resources folder](https://github.com/benemanuel/letteris/tree/master/Resources).<br>

[Source used for bases of work is WLC Tanach from Unbound ](http://unbound.biola.edu/downloads/bibles/wlc.zip)


# Tools used (recommended) See tools in Tools folder
- [BabelPad](https://www.babelstone.co.uk/Software/BabelPad.html): to edit UTF8 files easily
- [BabelMap](https://www.babelstone.co.uk/Software/BabelMap.html): a tool to see character mappings (not necessary)
- [EzraSIL](https://software.sil.org/ezra/): Font with good placing of Nikudot and Taamim

# Hebrew unicode
- https://unicode.org/charts/PDF/U0590.pdf
- https://en.wikipedia.org/wiki/Hebrew_(Unicode_block)

