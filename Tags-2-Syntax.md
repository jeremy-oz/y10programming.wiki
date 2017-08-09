# Tags 2 - Syntax

## Basics

* Start and closing tags
```
<h1>Hello World</h1>
<br/>
<img src="cat.gif" />
```

* Attributes
    1. Important attributes: Block v Inline

## Common tags

* Headings (block)
  * Don't use them to control the look of the headings.

```html5
<h1>, <h2>, <h3>, <h4>, <h5>, <h6>
```

* Paragraphs (block): 
```
<p>...</p>
```
  * You should only put inline elements in it.
```
No ~~<p>outer paragraph<p>inner paragraph</p></p>~~
```


* Divs (block)

```html5
<div>...</div>
```


## More tags

### Ordered lists

```
Ordered lists

<ol>
  <li>Adelaide Crows</li>
  <li>Geelong Cats</li>
  <li>GWS Giants</li>
</ol>
```
<ol>
  <li>Adelaide Crows</li>
  <li>Geelong Cats</li>
  <li>GWS Giants</li>
</ol>

### Unordered lists

```
Sport I do:
<ul>
  <li>Table tennis</li>
  <li>Netball</li>
  <li>Basketball</li>
</ul>
```
<ul>
  <li>Table tennis</li>
  <li>Netball</li>
  <li>Basketball</li>
</ul>

### Link breaks

Empty lines will not create line breaks. You need to use br.

```
<br/>
```

### Images (inline)

```
<img src="https://www.scientificamerican.com/sciam/cache/file/00C26211-1929-48CB-86D89EC8243D933E.jpeg" />
```
<img src="https://www.scientificamerican.com/sciam/cache/file/00C26211-1929-48CB-86D89EC8243D933E.jpeg" />

* more attributes
Why are we adding these attributes?
    * alt="Discovery of Gravity Waves": show "Discovery of Gravity Waves" when images cannot be shown or downloaded.
    * width="250": set the shown width; you can set the height.
    * title="Gravity Wave": When you hover your mouse 
    * id
    * class

```
<img  
alt="Discovery of Gravity Waves"
width="250"
title="Gravity Wave"
id="sci001"
class="science"
src="https://www.scientificamerican.com/sciam/cache/file/00C26211-1929-48CB-86D89EC8243D933E.jpeg" />
```
<img  
alt="Discovery of Gravity Waves"
width="150"
title="Gravity Wave"
id="sci001"
class="science"
src="https://www.scientificamerican.com/sciam/cache/file/00C26211-1929-48CB-86D89EC8243D933E.jpeg" />

