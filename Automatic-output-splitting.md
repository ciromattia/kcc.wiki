Source directories/archives need to use one of three directory structures.

The most common issue is having a cover image and individual chapter folders on the same level. Move the cover image into the first chapter's folder, renaming as necessary to ensure it is first in the file order.

Due to limitations of **KindleGen** and **Kindle** itself maximal size of output file is limited by KCC.
Input will be automatically split into multiple _MOBI_ files if the correct file structure is used.

**Naming conventions presented below are NOT necessary.** Only structure matter. Directory structure is also used to generate table of contents.

![FS](http://i.imgur.com/NY8MZAl.png)


**Variant A** - Output will be divided into ~400MB parts.

**Variant B** - If option _Output split_ is enabled every subdirectory will be placed in separate MOBI file. Otherwise, output will be divided into ~400MB parts. Splits will occur between chapters.

**Variant C** - Every volume will be placed in separate _MOBI_ file.