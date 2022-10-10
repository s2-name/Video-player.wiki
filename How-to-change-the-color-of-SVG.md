# How to change the color of SVG

Let's consider two ways to change the color of an image in .SVG format.

## Using the constructor on the website

In order to change the color of the SVG image, go to [website](https://www.iconfinder.com /), find the desired image and click "Open in color editor".

![Open in color editor](https://user-images.githubusercontent.com/80480605/194882545-7f957260-fa2e-4650-abc2-0687f1824d95.png)

Change the color and download.

![Editing](https://user-images.githubusercontent.com/80480605/194883043-9139e6bb-36fd-4f49-b3dd-d69568ac8281.png)

## In the file.svg

If you downloaded an image from a site that does not provide for color change, then open the image file in any text editor.  You will see approximately the following structure:
```
<?xml version="1.0" ?>
<svg viewBox="0 0 96 96" xmlns="http://www.w3.org/2000/svg">
<title/>
<g>
<path d="M30,0H6A5.9966,5.9966,0,0,0,0,6V30a6,6,0,0,0,12,0V12H30A6,6,0,0,0,30,0Z"/>
<path d="M90,0H66a6,6,0,0,0,0,12H84V30a6,6,0,0,0,12,0V6A5.9966,5.9966,0,0,0,90,0Z"/>
<path d="M30,84H12V66A6,6,0,0,0,0,66V90a5.9966,5.9966,0,0,0,6,6H30a6,6,0,0,0,0-12Z"/>
<path d="M90,60a5.9966,5.9966,0,0,0-6,6V84H66a6,6,0,0,0,0,12H90a5.9966,5.9966,0,0,0,6-6V66A5.9966,5.9966,0,0,0,90,60Z"/>
</g>
</svg>
```
Add the fill="color" attribute to the <svg> tag, where color has the format: #xxxxx (required 6), color_name (red), hala(x, x%, x%, .x), rgb(x, x, x), none (no color) to color all the elements or add fill="color" to <path> to color a specific element.
`<svg fill="#ffffff">`
`<path fill="rgb(25,250, 0)" />`