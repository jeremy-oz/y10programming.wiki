# Tags 5 - Tables and Multimedia

## Tables

Tables are powerful but also difficult. Some people say it's evil. See if you can conquer this trick thing.

An HTML table is defined with the `<table>` tag.

Each table row is defined with the `<tr>` tag. A table header is defined with the `<th>` tag. By default, table headings are bold and centered. A table data/cell is defined with the `<td>` tag.

How to remember these tags:

* th -> **t**able **h**eader
* tr -> **t**able **r**ow
* td -> **t**able **d**ata

### Basic tables with `<tr>` and `<td>`.


```
<table>
    <tr>
        <td>2</td>
        <td>7</td>
        <td>6</td>
    </tr>

    <tr>
        <td>9</td>
        <td>5</td>
        <td>1</td>
    </tr>

    <tr>
        <td>4</td>
        <td>3</td>
        <td>8</td>
    </tr>
</table>
```

<table>
    <tr>
        <td>2</td>
        <td>7</td>
        <td>6</td>
    </tr>
    <tr>
        <td>9</td>
        <td>5</td>
        <td>1</td>
    </tr>
    <tr>
        <td>4</td>
        <td>3</td>
        <td>8</td>
    </tr>
</table>

### More Advanced table using `<tr>`, `<th>`, `<td>` and `<caption>`
```
<table>
    <caption>ATAR Report Card</caption>
    <tr>
        <th>Name</td>
        <th>Subject</td>
        <th>Score</td>
    </tr>

    <tr>
        <td>Josh</td>
        <td>English</td>
        <td>41</td>
    </tr>

    <tr>
        <td>John</td>
        <td>Maths</td>
        <td>38</td>
    </tr>
</table>
```

<table>
    <caption>ATAR Report Card</caption>
    <tr>
        <th>Name</td>
        <th>Subject</td>
        <th>Score</td>
    </tr>
    <tr>
        <td>Josh</td>
        <td>English</td>
        <td>41</td>
    </tr>
    <tr>
        <td>John</td>
        <td>Maths</td>
        <td>38</td>
    </tr>
</table>


## Multimedia

### Music

* [BFXR game sound maker](http://www.bfxr.net/)
* [Free music archive](http://freemusicarchive.org)

## Add music and sound using `<audio>`

More information and how to use `<audio>` tag see the [link](https://developer.mozilla.org/en/docs/Web/HTML/Element/audio).

```
<audio controls>
  <source src="sounds/Chase_in_Hongkong.mp3" type="audio/mpeg" controls>
  Your browser does not support the <code>audio</code> element.
</audio>
```

<audio controls>
  <source src="sounds/Chase_in_Hongkong.mp3" type="audio/mpeg" controls>
  Your browser does not support the <code>audio</code> element.
</audio>


## Video

```
<video width="480" controls
  <source
    src="videos/mechanic.mp4"
    type="video/mp4">
  Your browser doesn't support HTML5 video tag.
</video>
```

<video width="480" controls
  <source
    src="videos/mechanic.mp4"
    type="video/mp4">
  Your browser doesn't support HTML5 video tag.
</video>


More information and how to use `<video>` tag see the [link](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)

## A tricky exercise

Put a picture, an audio and a video in a table
