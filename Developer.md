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
![structure](https://www.plantuml.com/plantuml/svg/bLRVRzem47xtNs7n0bK9rLvHbbNh3sqIL5sXtSCq8PCOi1PYP3kKgkl_lhDZGsAIm7Y8YFDzTxxptNU-bee8bQzJB9N8OvKBYcAoKOndU4p4duI_PbC-8ehkS9mIAN72o5AGDK9TyqubAjOT-f48IGKEGx2iM1n5-1rX-5s-5miVsXFBbhz-ut4oOXcLW5rI1S0mt0Ys1LzOwdUFTijYlIqYtiB2GXy_qINTHNXATqhid1b3cyqyzfQp1F0a6IUtFCxND5EzmWnU9_SifOz4hIuyqfYeU5KyuR6wIscPbyBcMnZVm9c6E3YaKBN0HqogCw4_SgvEcxtXQKfZUvBwFHUIRV-VzvMdoJ5fC8WL5uE1UIaPA1T1xm9zxAj3hKvNHlCHQ_wf8wxTFJWbQwgea2w6ZLwHBUcTlDpdcJ7XABGu-89prMsfadPgKsK9jgl5TwzQS-rIQl9i4srQzObc2HLrkGxszFaRzDcCPRhk6ZvDyddglXwshWdsUAB2dUbY3sLiV3VMp-nlox1EMqdrtVrJC4NDXlOTVj68ExEV3mI_dTlHvMvkHzfupmDNEhyTwhLxExZSu-r8hRKdaHCzL1xew-YSV3cmxbIOB9jLhqrXAlLT5fXaoc5lRHL_Gz8uJmaOnJ7yhPrAOCSD0-JHBI3csPOALLC_bTPjufNpTr3J9lHnyewG6oq1UhyEox9DhkgccSdsc32dJJ21YLXA8nxTSdBiN6SPoEQ2nD2LfQzMiwspcsAVBXF65fd3HnAhKiB3QVyvygYMKz7qooasWbrTVCOlH7ZQFpkkaOExtlHB8VFuCyxoDEtZPxmbee_zazhBffRjKf1Xc73eI-eO-sfookF2jnJgb2OCEUH3i8G2fIb7Hpk_hBhl5Sxz6Aovfa32ID_Du2WVG2Caok291Lkk5EQBQjiCXyTIYNYke6wWUd171xJhu0M80imGThW9Oibp0VLWlo2mXxKVv7chXeDog2OphWQJj_MSfooMFZMb2yEiNY26GsMkTWXk0NUxhiIA5_MEzBfDGeijDo27mxMvFnpRqUikYpNskayKGe1nBb6v1yA_Wq6ft53bKn3uyNl51G1zK4wnEfywc0Vvngvwr-Z0ATiU7qIbo0whGLGzP7GDV-1Y_my0)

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