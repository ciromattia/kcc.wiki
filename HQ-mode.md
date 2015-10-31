By default **KCC** resize all pages to target device resolution. Panel View created by **KCC** zoom that resized image x1.5. This method obviously cause lot of blur - but it is acceptable as PV is not very often used feature.

_HQ zoom_ option allow to create higher quality Panel View. **It don't impact quality of non-magnified view in any way!**

Enabling this feature **require source files with resolution bigger than target device resolution.** All pages that don't meet this criteria will use normal x1.5 zoom. Other will use separate image file for PV - it will display these pages in their original size.

Be aware that enabling this mode will highly increase size of output file and might affect time needed to flip the page.