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
-w, --watch - Watch a directory or file /n
-r, --recursive - Recursively watch directories or files
--output-style - CSS output style (nested | expanded | compact | compressed)
--indent-type - Indent type for output CSS (space | tab)
--indent-width - Indent width; number of spaces or tabs (maximum value: 10)
--help - Print usage info
```

***

## Tutorial

[Sass-Tutorial](https://tutorialzine.com/2016/01/learn-sass-in-15-minutes)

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

### 2. Mixins

You can think of mixins as a simplified version of constructor classes in programming languages - you can grab a whole group of CSS declarations and re-use it wherever you want to give and element a specific set of styles.

Mixins can even accept arguments with the option to set default values. In the below example we define a square mixin, and then use it to create squares of varying sizes and colors.


```
@mixin square($size, $color) {
  width: $size;
  height: $size;
  background-color: $color;
}

.small-blue-square {
  @include square(20px, rgb(0,0,255));
}

.big-red-square {
  @include square(300px, rgb(255,0,0));
}
```
Another efficient way to use mixins is when a property requires prefixes to work in all browsers.

```
@mixin transform-tilt() {
  $tilt: rotate(15deg);

  -webkit-transform: $tilt; /* Ch <36, Saf 5.1+, iOS, An =<4.4.4 */
      -ms-transform: $tilt; /* IE 9 */
          transform: $tilt; /* IE 10, Fx 16+, Op 12.1+ */
}

.frame:hover { 
  @include transform-tilt; 
}
```

### 