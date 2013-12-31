Due to limitations of **KindleGen** - tool used by **KCC** to create _MOBI_ files - maximal size of output file is highly limited.
Fortunately **KCC** will automatically split tasks into multiple _MOBI_ files **if provided input files are using use proper structure.**

For now **KCC** support three directory structures. If none of these structures will be used creating MOBI file might fail.
**Naming conventions listed below are NOT necessary. Only structure matter.**

If input directory have more than 250mb and variant with volume directories will be used **KCC** will create separate MOBI for each one.

![FS](http://kcc.vulturis.eu/img/FS.png)
