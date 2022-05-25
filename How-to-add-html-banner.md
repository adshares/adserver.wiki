# Adding an HTML Banner

Upload your HTML banner as a zip archive with a standard folder structure about which you can read below.

## Folder Structure

![css, img and fonts folder plus 'index.html' file](https://raw.githubusercontent.com/wiki/adshares/adserver/folder_structure.jpg "zip folder contents")

Place your images inside img folder, your css styling files inside css folder and files with fonts inside fonts.

## Index File

Your index file should have a [valid HTML structure], with links to your styling sheets (e.g. 'main.css'). 
```
    <!DOCTYPE html>
    <html lang="en">
    <head>
    <title>Page Title</title>

    <!-- stylesheet link -->
    <link rel="stylesheet" href="css/main.css">

    </head>
    <body>

    <h1>My Heading</h1>
    <p>My paragraph.</p>

    <!-- path to an image inside img folder -->
    <img src="img/my-product.jpg" alt="my product">

    </body>
    </html>
```
[valid HTML structure]: https://validator.w3.org/
