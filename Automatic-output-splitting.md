Due to limitations of **KindleGen** and limited space available on newer Kindle models maximal size of output file is limited by KCC.
Input will be automatically split into multiple _MOBI_ files **if correct file structure is used.**

For now KCC support three directory structures. If none of these structures will be used KCC will try to create a single MOBI file. If input batch is very big conversion might fail due to **KindleGen** or memory  limitations.

Additionally directory structure is used to generate TOC used by all Kindle models.

![FS](http://kcc.vulturis.eu/img/FS.png)


**Variant A** - Output will be divided into ~400MB parts.

**Variant B** - Output will be divided into ~400MB parts. Splits will occur between chapters.

**Variant C** - Every volume will be placed in separate _MOBI_ file. If single volume will be too big it will be split into smaller parts.

**Naming conventions presented above are NOT necessary. Only structure matter.**