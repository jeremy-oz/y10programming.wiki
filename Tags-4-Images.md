# Tags 4 - Images

## Image file types

* JPEG (.jpg and .jpeg), GIF and PNG
* SVG and BMP
* Remember file extensions (.jpg ... ) when using them
* Look at request/response cycles and size is a big factor of usability of your web site.

## Image Editor

* Free Gimp
* [Edustar Apps from the Education Department](https://www.edustar.vic.edu.au)

## Attributes

* We should keep them minimal but we will use some of them here so you will know how to use attributes.
* examples: width and height

```
<figure>
  <img src="JONG%20Lin.png"
       alt="JONG Lin">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>
```
<figure>
  <img src="http://s.afl.com.au/staticfile/AFL%20Tenant/WesternBulldogs/Player%20Profiles/2017%20-%20Profiles/JONG%20Lin.png"
       alt="JONG Lin">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>


```
<figure>
  <img src="JONG%20Lin.png"
       width="500px"
       alt="JONG Lin">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>
```
<figure>
  <img src="http://s.afl.com.au/staticfile/AFL%20Tenant/WesternBulldogs/Player%20Profiles/2017%20-%20Profiles/JONG%20Lin.png"
       alt="JONG Lin"
       width="500px">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>

```
<figure>
  <img src="JONG%20Lin.png"
       width="500px"
       height="200px"
       alt="JONG Lin">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>
```
<figure>
  <img src="http://s.afl.com.au/staticfile/AFL%20Tenant/WesternBulldogs/Player%20Profiles/2017%20-%20Profiles/JONG%20Lin.png"
       alt="JONG Lin"
       width="500px"
       height="200px">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>

```
<figure>
  <img src="JONG%20Lin.png"
       width="200%"
       alt="JONG Lin">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>
```
<figure>
  <img src="http://s.afl.com.au/staticfile/AFL%20Tenant/WesternBulldogs/Player%20Profiles/2017%20-%20Profiles/JONG%20Lin.png"
       alt="JONG Lin"
       width="200%">
       <figcaption>Western Bulldogs Player</figcaption>
</figure>

### Resize pictures