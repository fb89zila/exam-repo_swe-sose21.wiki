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
![structure](https://www.plantuml.com/plantuml/svg/bLVVRzem47xtNs7n0bM1QgyeowhrXpO9ggv0zp1DbKaCM0inyWzArVL_tzcn8J4Xi3v4nFc-k_FvxZltMYeYb5vbM2gX4wK5HGbPAyPpF2BYJyfVymaV4aMtECc8b3XbP2782g6sVQSI5UiU_KY4f0974LXMB8bZ_8um_5s-5miVnXFB5xz-ur4wP3cLW5rG1S0eMWks0LzOclU0TiiI4nOHRr5XeOkVw89kOpoXMoMsteoblRm4x0rdAU19EaflUQ9ND5UTmWnUfVSieuz4BIy2qeYeP5ayuR6yosYPbq7m3OnluCn0F1nIg1hWGoRLcT0VcglJPczubj74dQHvrqAopV_pll8iFIJr-udYej-tBoK3vIBeNA2FNNMevUdAE7x4Xd_gY6kZ1wTaHHKLqkzXRLPaGth7p_SwjoOyXHO7Nt2ksWrLqamzLbc2RMlnxQl6NFkKsZoxHDjMVQ9vIaLThdix-kmD-ko5vQRkZdmQwrdcl-v3DmHtF77XpdPnWB8slblhP_QtOpYdZQJwxlufcA8se5s7Nnp5dTdFUqBOpiteSZSt8zr-pmDNEhyP6hHxCxZSuyr8exKdaMCpL1xew_2SV7cmwLIOBEjbfqbXAlLT5fXqmY6sfeg_8LcYCm96SG8_QwSIsF7300Lq1qXulg52rTHFfNMFyShvswlfCVHXyWwGQoC19bwFPVbQgxffPhCz8inh4qnW8XRIYaUxd1mtrraEiZad2NHbwQlJREVifeZJPyBQ8ZFuI19LIdWqwKxZWEeu5Ks_d60hsDN5ANuc8j1-hm3UsIuV1n4TrD8-hCxaIp4Ey6USwophuYdU4D75uOdkvDN8UoaPKPHow5_g6Rkgy_7ve1o5UaMA8WvH2fPIe9mT-MNLVQTm7kx1cJksaIWsTpWuyWVG4eboU6B15ak5-RpQNeF1eQGYhXNK5rGPRfaDRLju3k81iuRjRunOSYsWRjmN1FQmyOC2RzNj80rLPyTQV_oscl6C9JAaPdHkcTMBnc2Wx1KGmMtXRjkMMF6YBv1PTqbeiEK7wM2milUCGpjctMUnnbxxYS8MOEnBLEwLw6-_NoetLFdKwuNx3ueB0EQWlBArFhKmx-crMmskspslW3jyBoxjRB_QYwk7ZAxX1_m3y0y0)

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