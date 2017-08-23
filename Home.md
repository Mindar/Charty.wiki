# Charty Wiki
Hey there! This is the Charty Wiki, you will find all of Charty's documentation in here. If you're new here, why don't you start with the tutorial?

## Tutorial
Right now there isn't much to say about Charty, because it's still under development.
A very basic sample is available in the repository's `./samples/basic` directory. You can use Charty by adding `charty.js` to your website and then simply add a `<charty-linechart></charty-linechart>` element to your html. You can give your chart a title by putting some text between the opening and closing tags. To load a data file (right now only *.csv files are supported) you can add a `src="yourfile.csv"` attribute to the linechart tag.

Overall your code will look similar to this:
```html
<html>
  <head>
    <script src="charty.js" type="text/javascript" async></script>
  </head>
  <body>
    <charty-linechart src="yourfile.csv">Custom titles, yay!</charty-linechart>
  </body>
</html>
```

At the moment the rendering is **very** hardcoded. The chart doesn't automatically scale to fit the data, in fact, it doesn't even manually scale (it applies a hardcoded scaling factor of 4 on the x-Axis). The data loading is also very hardcoded. While you can certainly load your own file, charty expects it to be in a certain format. Specifically it expects the first line to be a (ignorable) header. Charty expects that every datapoint is separated by a linebreak (`\n`) and that the x and y coordinate are separated by a semi colon (`;`). This will be fixed in the near future.