Many decoders for legacy Chinese encodings produce PUA codepoints for certain characters. Such assignments can cause problems as multiple PUA agreements exist. Since almost all of these characters have formal assignments, PUA is no longer necessary for expressing characters. For consistency, it is generally desirable to normalize such characters to actual formal values. [`ChineseUtils.normalize`](https://github.com/stanfordnlp/CoreNLP/blob/master/src/edu/stanford/nlp/trees/international/pennchinese/ChineseUtils.java) warns against PUA codepoints found in strings.

## GB 18030 & GBK

GB 18030 & GBK used a total of [95 PUA codepoints](https://en.wikipedia.org/wiki/GB_18030#PUA), and even the latest (2005) version of GB 18030 contains 24 PUA codepoints. 

## Big5-HKSCS

The [HKSCS](https://en.wikipedia.org/wiki/Hong_Kong_Supplementary_Character_Set) extension of Big5 uses EUDA areas in Big5, which are [mapped to PUA codepoints](https://en.wikipedia.org/wiki/Code_page_950#Private_Use_Area_usage) by naive Big5 decoders. However, as the characters in HKSCS are well-defined, publishers of the HKSCS have provided separate mappings for the extended parts where available. PUA-free mappings are available for [2004](http://moztw.org/docs/big5/table/hkscs2004.txt) and [2008](http://www.ogcio.gov.hk/en/business/tech_promotion/ccli/terms/doc/hkscs-2008-big5-iso.txt) versions of the standard.