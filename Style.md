# The `style` Parameter

In 1.0.0, most elements can be styled and customized with basic CSS styles without worrying about `customRender`. The `style` parameter is a powerful tool for customizing your HTML/Flutter page.

## Basic Usage

`style` takes in a `Map<String, Style>` (A map of CSS selectors to `Style` objects). Styles are automatically cascaded, so inherited values are automatically applied to children elements (e.g. you don't need to explicitly set the color of the child of a `<p>` tag if you've set the color of the `<p>` tag itself.)

#### Example: Styling HTML

```dart
Html(
  data: ...,
  style: {
    "h1": Style(
      fontFamily: 'serif',
      backgroundColor: Colors.black,
      color: Colors.white,
    ),
    "p": Style(
      border: Border(bottom: BorderSide(color: Colors.grey)),
      padding: const EdgeInsets.all(16),
      fontSize: FontSize.larger,
    ),
    "p > a": Style(
      textDecoration: TextDecoration.none,
    ),
    "#footer": Style(
      display: Display.BLOCK,
      whiteSpace: WhiteSpace.PRE,
      backgroundColor: Theme.of(context).primaryColor,
      fontWeight: FontWeight.bold,
    ),
  },
),
```

### Available CSS Selectors:

All basic CSS selectors and a few advanced CSS selectors are available for styling your HTML document. Below is a list of some of the basic CSS selectors this library supports. There are more selectors available than those listed here.

* `*`
* `element`
* `element, otherelement, ...`
* `.class`
* `#id`
* `element > childelement`
* `element descendantelement`
* And more...

## The `Style` Class

The `Style` class represents all the available CSS properties of any element. All available CSS attributes are included in this class, and any styling beyond what is available in the `Style` class should use [`customRender`]() instead.