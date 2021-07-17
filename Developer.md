# Developer section
### Contents
- [Introduction](#introduction-)
- [Activity diagram](#activity-diagram-)
- [Class diagram](#class-diagram-)
- [Class reference](#class-reference-)
- [Used regular expression](#used-regular-expressions-)
- [References](#references-)

## Introduction [&#x21A5;](#developer-section)
This is the developer section of the wiki.  
It will contain a references to used assets as well as information about the program and source code.

## Activity diagram [&#x21A5;](#developer-section)
![program_flow](https://www.plantuml.com/plantuml/svg/hLLBRzim3BxxL_1MzvHxFMm50WmOi0737jXkWoBJiL1PSYKwRlxzACkFELQR5PiE1XAH7pz-VEZUat3KDHfQPuzEDBygRVji-3S3FdTVK9JmIRY7qlO6IYkx1Ws1LWPzCPYe2dBbeH5K0seCr-zkWMeqa9_Htmv6uVXUaQmXftEBOAl5UBO8HmgFa7jbZXhX91nKdP6ah5cR3UG-2yV6qNPpoxvA71Xa0YYs07k7WX2KuOoD3AmsDk_PUo-qxBGWwue4LsC9LDF6RB1SyzpT93oQJfFQy4ia-9sjfHRUGsNTvdg0QQDC0vHFqUF2EFNqUl3W9YyXRtRpJpHbh6YMBNfQSq97Ksc1B7mKt_1diTZqjMB6UP2KooSQ97JSO8opjrfZGecxINu4XuyTUYekxiUeIxG_E8xnZ8N6EeHsYZas9kfOmYLaw6Tf3Gdk2ZXONUvavxmw8H0-FTFQaKOjp15d5YlVDUDjK2QggcSd9GPErBRcwGoZcAZkfIWmsQPwH2jFMuoWHAMS3-FE7vuHUc6yLz6_XWq21linU03OpjzMXxGUC-m7uqDEoW3tBILGn-tH7QvbD9hyKr8Znl_FAmaSKtliBFrLkGV3508sBPqJ2A8iWNex5ypWWRVZGtAdl2cn4hnztaAhUKw61ashNGk_O5sNE92u8F0QUGSC7dNReXDXa_ZYIWcMBRRSnPVlXrEySMJK5Sluv769PeMdnx38s2sxvmy_fBy1)

## Class diagram [&#x21A5;](#developer-section)
![structure](https://www.plantuml.com/plantuml/svg/bLTTRzem57tthx1uWQf0jLUKPTNweLM2hYkqUvYcoYG6h2KsiXrArVM_xzgnGn98O7s8Y7FElTV7zyEzL9f8dQK9LbfcaSuaHH5PQoOudX3v9nQlV2R6HDCjZXAY58uPMKgI8jIrxrIXVDsZ7uXKLE8W0CkQHM68tn66l_FtVE73U69y-UitdiHZnga2x99g00R1Mh8D-CBAlDTeromoOH7v5kGM-lYHBkasn3EwrNBhpLZQoqkDlH4i1Zo99_6rYBAKSjtBpU0qlcK9VI1wTLOZJOYELlaJ7gkRX9Pv2GJVmlW6pWp4mq52tG8VCwLFXFx8X3vkzaea2OtSIPhtJ2gs-N_ULv74-wJXCD923eVsfMIWd0IzC_HHP8TU7S-CvYCs_6D7V31wS4fIggbKVWzhiw9Qv9q-tsRScl0KcXzyphdejcH9ExKfioJR7iHtBrgrzf9QdPtGjbGVAO-fFAJreA3Ftw3ENXWtUTVmQPhD4_zr5xeXkEC9StUsYcieQ-FEMZ-nlXt3EMqb7Qxkdv9fQWCgAloi4NTYFUy8zN9kHvUhkHtfzdiQk5BvxT1QkRU3opNUZZIzzYXoQeRAFNqTdwAN1vjAXScoNlNQEamblyiD9fu9YAqju--kI19b2G6hE8AV1ySI6FBJ0DNu3X09lg5I7qYWIkqsySe2xjff4tfVlJtaslG04w_7ChxEzA5nPkMU4EQR4unW8fVATezkMHmts1c7lhaW4Qr8vvgsStQLn-cLiBR873wIIECTAvZrdy8QrN4gJVryXct7hYu-uMSYQytVjm3lhD1ZBwAzPDg5rPjzoUS1_envbYHz_8GtHFPn_KIB_chwUqcC88W5533rZ2BjV7m-A4UXlYK5WO0e9OifK4wE_BpglfSxh-_1cMlQI12QInmS-Jqq4uKuFB5aovN6Ob6jhz5elwSYaMd8ByWot34RsdRm0he731kskp9Y9J89UUE-8B27ZHzKyrRT3ieWw-nS6qxVqhb8MAJgr8GkBBDwqnYDjBq38hWkt6ox2ckHrmKowqw45bj-aev6gRrexDinwrx59dl5jeoyttdoXWMd80lK7mSnYCO4QvRI4g_xI67hS5zGg5nZmT_Xi9IcgF9fCAZhLajA09W8V4liVEfWCSZMRhLsJn_urbdW1s59aTtg8Amc1xg47_2Vmpy0)

## Class reference [&#x21A5;](#developer-section)
The documentation about the classes and their members can be found [here](https://fb89zila.github.io/exam-repo_swe-sose21/).  
The site was generated with [doxygen](https://www.doxygen.nl/index.html).

## Used regular expressions [&#x21A5;](#developer-section)
### MarkdownParser (Dictionary<string, Regex> TextRx)
|Markdown|Dictionary key|RegEx|Description|
|---|---|---|---|
|Math element|math|[regexr.com](https://www.regexr.com/61ofg)|Groups[1]: type of element<br/>Groups[2]: element<br/>Groups[3]: parameter for output|
|Headline|headline|[regexr.com](https://www.regexr.com/61ofp)|Groups[1]: length equals type of headline<br/>Groups[2]: text in headline|
|Lists|list|[regexr.com](https://www.regexr.com/61ogt)|Groups[1]: length/2 equals depth of list<br/>Groups[2]: item text|
|Quotes|quote|[regexr.com](https://www.regexr.com/61oj2)|Groups[1]: length equals depth of quote<br/>Groups[2]: item text|
|Bold|bold|[regexr.com](https://www.regexr.com/61nv6)|Groups[2]: bold text<br/>Used first in case of nested cursive text|
|Cursive/Italic|cursive|[regexr.com](https://www.regexr.com/61nv3)|Groups[2]: cursive text|

### MathParser (Dictionary<string, Regex> MathRx)
|Markdown|Dictionary key|RegEx|Description|
|---|---|---|---|
|Function f(x)|svfunction|[regexr.com](https://www.regexr.com/61p25)|Groups[1]: input or variable<br/>Groups[2]: equation term<br/>Groups[3]: variable in equation term|
|Output parameter|params|[regexr.com](https://www.regexr.com/621hl)|`MatchCollection` with Groups[1] being the parameter|

> "RegExr is an online tool to learn, build, & test Regular Expressions (RegEx / RegExp)." - regexr.com

## References [&#x21A5;](#developer-section)
### Math.Net
- [Website](https://www.mathdotnet.com/)
- [NuGet profile](https://www.nuget.org/profiles/mathnet/)
- [Numerics NuGet site](https://www.nuget.org/packages/MathNet.Numerics/)
- [Numerics Class Documentation](https://numerics.mathdotnet.com/api/)
- [Symbolics NuGet site](https://www.nuget.org/packages/MathNet.Symbolics/)

### LaTeX
- [Website](https://www.latex-project.org/)
- [Documentation](https://www.latex-project.org/help/documentation/)