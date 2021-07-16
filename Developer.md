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
![structure](https://www.plantuml.com/plantuml/svg/bLRRRjem6BxtKrZSXAf0jLkKiMezQ9EWwWhjBgQfCeaBraoCVA1KNTzzlvqu92O4naL4dE_xpmTVAasaDYkEbPOcqKPIb92rPYB34oB_fE8rcuanqNIB4qwKmYaZ2qbM24NkdIgKdtlqFP6AIXp785cpP3J2xmZ3x_mzF_YmcbYs-FKRJz8nowW2x89g0CRnMh8DwCBAlWUqQvPOiuXyYtC9FVn05tGxmZEwrNBhnJZQytF0tWYM0fwaa_HQ96P5CztDnU1LUiiulITwUHQG9aGdo_m9Z-KDfrKU1-DR6Dz0cOLuE8HGjy37JEaJeJ-CqCV5NWdEQL9aqhuRgTZc_tbV1K_tIOD1eeKS3DnBHK2r2BfdwAEi3hqyNXc7KspvnrBSQ3qe9IkggLJUXxKzKItXdJxTcio9y1IQ9pxdN4GjLT9EFLHPacqRyT55QwnzI5sSYq2xLdsWMKfbKwpx9Nt-1dtsp39RTmS-JSsS-wyxqosXICyeL-UwE40v6T-Tz1Fxks0KIbj9pTtzKp9DdK5bXvyTn9tOppj2sCxjw6etjoCBVqy3rpg_7HgqUpkuskFjI3jhZoAdTgdSqTVnAV7oODkfi5dMosxRXAdLTtN0f3C1jhLL_1NXYU44XE84_ZPk9P3Zbm4Aw0KW4Tc6IjrGFxNMFSIhncytJG-XzuEtXrpR4M3jzLYMhOrkscOksXF2_6o23KpaGhdX4LM3K-nrCWSSINGbSF6izrYExK9V4ONQR3wVOJTuwuUF-8d8O8RxJlRAIh-kyWZu63VKnCwixknBFjRnPvmPpdlu4M-8xE4mC-MOj6Ewud8SfmBwa7f6MJtUFczKGQ5-iiIn02ibIobGJhRylAw-coiFVIZ47N8a7jcx6AJk3cQ2GXayiMIBfSRYfTucm-7-Q4J2QAWJg1RSiGvjE_W5XW3i3BQx-M4bZ4oe_u907hPwKA2jxWuoK3rkFGscRwkvu2nH8PNJ5yUiNnY6G-skSWYs_iqsKbYBlBwHFI-2q2BBByJXSENk2_joxBcFOeEyw8622x2-5OgYQa_4V_jzF35SCoZXYgiX98X4K6O0i2dpiwhpgOD5twoBq-02tVSphSJtHnKVTwVzKJtTw1B-m9N-7m00)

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