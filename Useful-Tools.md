### [GhostScript](https://www.ghostscript.com/)

This tool, among other functions can convert PDFs to Images.
The documentation is somewhat complex, but you can go directly to [this page](https://www.ghostscript.com/doc/current/Use.htm) in order to find a more straightforward set of parameters definitions.

This is the command line we use to convert PDFs to PNGs:
```
gs -sDEVICE=pngalpha -o file.png -rXXX file.pdf
```
A brief description of each part of the command is as follows:
- **gs**: ghostscript cli
- **-sDEVICE=pngalpha**: String device equals pngalpha
- **-o file.png**: Output file name
- **-rX**: The output resolution (X is an int)
- **file.pdf**: Input file

This works great for single page PDFs, if we want to convert a multipage PDF we will have to use something like:
```
gs -sDEVICE=pngalpha -o file-%03d.png -rX file.pdf
```
This will export all pages of `file.pdf` to pngs called file-001.png, file-002.png etc.

If we want to specify a single page from the PDF to convert, we can use:
```
gs -sDEVICE=pngalpha -sPageList=1 -o file.png -rX file.pdf
```

***

### [ImageMagick](https://www.imagemagick.org/script/index.php)

ImageMagick is a very powerful tool to handle image processing tasks, we can use it to improve the quality of our images to optimize the OCR processing. To know more about this tool, access the following links:
- [node-imagemagick](https://www.npmjs.com/package/imagemagick)
- [ImageMagick official documentation](http://www.imagemagick.org/script/index.php)