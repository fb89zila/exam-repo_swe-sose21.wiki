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
![program_flow](https://www.plantuml.com/plantuml/svg/hLNBRjim4BphA_OMv-HxLRG10XGeq5xwG7ihrkBA8a8jLN9bnNzVah9bosBYf2qFWa0EP_RDEo_ef6yDTCvk7RQ_QcE78kqM4DQRBuGAFgDxK7PWKBRgMs81evbycI2wXfNsqA8qG8RYyVjRa8OOLdlojmaKr_h63rgg1bQoxmXiVO9FcBWgz0GhhzlE4DGzLw8jpo79jEy1LXdq7chh5iTUypRStw7Jk35KPYJQteW-0lvUAT5qPre-AuRYzEFhoUErwfoIM8rnd7PkriNq7xFHe0VDNVz47fBgFPggDoW4o0fcPy6Ce0fYuHD-evzdoYOwmlQ2wiEJU5QwBl8tevsLPK7D7ZRMg7NLEwzt14AFpnhU86zfKflTdSTzANeoA5N8HJMEmfdKDQ47Oi5dadTlUKVkv3mSiRaICDhBaYD6ejREnwOAdz1xyamJpTI_nZu5fk4W7WdA1JIVjcKy9jgFxADFcY6KfMHO3ntQRwvvT83yarC7Zl_lLvPuTErtR-L5wKx070ErdUmp3AWKo62dX35j7E53TcIyLLHZ62xle3EXJrA1vgCTEtxYkXxYQCI50Qy9R-9W2xOZXt5a-l9A2kOpQpmRtvSVJeSPL8rn9JK-B255KuIFJqvPX6l5NVY4v-eF)

## Class diagram [&#x21A5;](#developer-section)
![structure](https://www.plantuml.com/plantuml/svg/bLPRRzem57xthpZgIwWAL7j56QlMYpQfJ5rBkuTfganYm9eJ8ryOLTV_lkCaJXCJBkCX8jRtdVjtd0jjg38s4w2DiecnYf64hWoNEKoe-ftAF_bKtbB3Df08gZMad2uKpGY9YdUcINdkqNTKQQOWZj6ouSbu3Ay4y7VsMXwyEKyyN_py1PFqbkTC8tR130BZUANu6ds1Tky1xOedBYogNkBIGX_ksO9jnZ1b6wCstan1UtuEs6l9KyJJT99UoSHcB3UzqWnawGqNx8wQvMb0cb2JBCidFfRNWZLv0eFVm_Y2pXp4mx64PW_ybcjp9FIxbUQmsKif14kgJhftgpHV_p_linJfDcauJ8nKms5feTtytYbvgwV2B0zFnExMElwXrdP6ZKvfnWnJsiU-SYTwJraVdcviNfZm55OslEISHtkcOpzrrqGflkd4H-UTDVQbBEfR5RYGvZtBKwRsrzZDLrNTSSagn1UWPb8A-9exy96oh1WFTYRsaRha-4DnmufGQacUTkwA4dca19kKK8E7y4qH7i9M6HyBRuds43ZGwY5uKw8bjjPVEfMu7hS7Or0RkgGYiOBYf462VxlTJEeTIG9w1KXalcRATFIeDTcxU6w5Ro-PNUZjkcmXLqufBbwFvVdAcgubNupYX78lNRoOg5heGcDHipZLTKTdYAE9QHGkdlOVQyLL_gegj5RNsHIAlTG-V8Gdge8LvtUSTrRdTLbMmDUuOnc_XzMRVYgt7do4t0hHXqTOKzM7i3FrDd5Rh95o7ASIfvnvHZqzFZuVL4LXNhznB35AnLE6bACZFskxxvNEmnmgSxiIYSVk4mLRzmtrfacEJr1yiJGWv-rjEHfjBo0YhS4vWPFXyDmbj3c1kP9P_NK3MbgLC9YZud3V4ZG5pWK97BKp8HO7fxZBXWylsKmAdkYGAjYyOBQlqj7851yt1E_3wqsamSXoj8axh_BVOyjV6QDHLjoastRSkIzWXxtedc4AUB5f4aLDESH_1mEOM64uJcyZrH0IL2AOC0IuRlarTVBX1EJ0hghJu9DouDTPZH-C6pc-dmx6xKwJ2_o37xd_0000)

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