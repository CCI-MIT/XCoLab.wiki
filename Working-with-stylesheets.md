# Introduction

We use [Sass](http://sass-lang.com/) (or rather SCSS, a sassy superset of CSS) to write our CSS rules. All SCSS stylesheets are compiled to plain CSS in the maven build cycle by the [sass-maven-plugin](https://github.com/GeoDienstenCentrum/sass-maven-plugin).

We also use [Bootstrap 3](https://getbootstrap.com/docs/3.3/) to provide us with some basic components, which we customize for our themes.

# Compiling the stylesheets

## In maven lifecycle

The stylesheets are automatically compiled when you run a maven build of the view. You can compile or package only the view by running `./mvnw compile -am -pl view` or `./mvnw compile -am -pl view` respectively in the root of the repository. It is also built automatically when you package the whole project with `./mvnw package`.

## On the fly

If you are working in the IDE, it's tedious and slow to always have to run separate maven builds. Luckily, the sass-maven-plugin also includes a watch goal to compile your stylesheets on the fly as soon as you save them (like `sass --watch` does). To do so, make sure you are in the `view` directory and run the following maven command:
```bash
./mnvw sass:watch
```

As long as you don't close the terminal or cancel it, your stylesheets will be compile automatically.

# Structure

The stylesheets are organized into scss partials in the `view/src/main/resources/static/sass` folder. There is one `main.scss` file for each theme in the `themes` folder, each of which will be compiled to a single `main.css` stylesheet (located in the `view/src/main/resources/dist` folder).

The partials are split into several folders:
```bash
base       # contains some page-wide defaults
bootstrap  # contains customizations for bootstrap components
components # contains custom components
pages      # contains misc styles for certain pages
themes     # contains override variable files for each theme
```

If you create a new partial, make sure you include it in the `_components.scss` partial, as it won't be included in the final stylesheet otherwise.