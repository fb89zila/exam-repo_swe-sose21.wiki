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
![structure](https://www.plantuml.com/plantuml/svg/hLPDRzim3BthLmYvkCLg5xi6Hb0iRR42zT2bHNSOXaAnbKIOR0Nwo59q-U-ZBDkp7JlsFd884kcHeXxvI5qfJQGsASTAInDh8ocAoLOpaU68oE-9-94zYNkYwHx7d2Y54qRMagG8UVb_gf1RBz4FH2egSHY2PytYsGo_8GoVTszkuM1FOjdwwpSS9VSiemgmQwe168PRoNPm5bRsVyliciKsB29VG-VX0Y_eckvd68BJSb-woSrUNleENL2IHCcrY4rACttcrd6Qt39E7uZUdBSCbq9mVASYsBhXj6x38VWUz4Sun6wNK1jX3_IUAJq2zcYMV1poin5wpC5p8nNRZK5-43mvXWL1h8KC0cVJJF_PEJfKTQ4tmpNHdzmKx8UIMtBqV6kot4yPBNKPSm5VUZsfFMtMLGgIxJkntcKdDIK3EIq5Bxcc5ZHBg3nDZIsGWfIPiyfLqnbRPi4ZzLHO58NLQzIosWcMu2-IQPg7Kkdel5Dl3ZbIEtMJje26y7KL3M5RKXg2D_Gq16w9QWXULvR3Lh99diGJD5rN3VwSyDXm0bM5O_ZfN1Q6KTMxNBByOZqMsOvAtS5-esPRS3YqeykqGCVtAm5RM-WsbXB2igtHjSQQ5r14M2asQCb4hbMk3Az-pMAwa2NWIAnnRU-jSV_YShqLVFZjun7md3uJUUmitX29OOUH9QUd9PG8Op5tzcP3kYcFhl8-TmosCh83sYvmT_iPSb640yoJjFBHxV20e0bMR4I6QzP9HjvpB2EpaPJa1YwGsVya1ghZtwa19mroUfqU43Hmfpyx4evv2KC1xYLBA5piRnCwmiaVfHHvdw13APJ1DvPilT5Oh9hpPJezRjb866tpD0c2Isut9dWbHLezvB0IHiOKhw17mOH2u0hR8r3he2PJo81eyw4VFBwcIy5PhDgcdAvoo-QROJfrxpW4W_zcxociXUicoAuNzpxXgnooqwbxCXpxiUibSHt-l0M5Ay0pG27FgxUYyAVlTuW5jI4TtGLrTPmStAAj_Npsomc0wWyelxPS38Z9-maMljaUUom0lZzh5WEwWX_mvFy5)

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