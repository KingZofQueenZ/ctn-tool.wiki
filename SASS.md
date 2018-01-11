# Node-Sass

[Sass-Github](https://github.com/sass/node-sass)

## How to install

npm install -g node-sass

## How to use
node-sass [options] <input> [output]

ex.: node-sass style.scss style.css

***

**Options:**

```
-w, --watch - Watch a directory or file /n`

`-r, --recursive - Recursively watch directories or files`

`--output-style - CSS output style (nested | expanded | compact | compressed)`

`--indent-type - Indent type for output CSS (space | tab)`

`--indent-width - Indent width; number of spaces or tabs (maximum value: 10)`

`--help - Print usage info`
```

***

## Tutorial

### 1. Variables

Variables in Sass work in a similar fashion to the those in any programming language, including principals such as data types and scope. When defining a variable we store inside it a certain value, which usually is something that will often reoccur in the CSS like a palette color, a font stack or the whole specs for a cool box-shadow.

```
$title-font: normal 24px/1.5 'Open Sans', sans-serif;
$cool-red: #F44336;
$box-shadow-bottom-only: 0 2px 1px 0 rgba(0, 0, 0, 0.2);

h1.title {
  font: $title-font;
  color: $cool-red;
}

div.container {
  color: $cool-red;
  background: #fff;
  width: 100%;
  box-shadow: $box-shadow-bottom-only;
}
```
