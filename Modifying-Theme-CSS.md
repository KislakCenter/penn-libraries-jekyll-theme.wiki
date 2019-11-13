

The theme.css file is located in `/css/theme.css`. You should not edit the `bootstrap.min.css` or `syntax.css` files.

Most Changes that you need can be handled by simply changing the css variable that are located at the top of the `theme.css` file. For information about css variable please see: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties

## Changing Fonts


## Changing Colors

```
:root {
  --theme-textfont: 'Open Sans',serif;
  --theme-blue-primary: #01256e;
  --theme-red-primary: #95001a;
  --theme-yellow-primary: #f2c100;
  --theme-orange-primary: #c35a00;
}
```

TODO: Explain how colors were chosen and assigned to variables

TODO: Explain how to figure out to change CSS for a specific element

### Web Accessibility tools












***
*Resources*
- [Upenn Style Guide Color](https://home.www.upenn.edu/about/styleguide-color-type)
- [CSS Variable](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [Designing Accessible Color Systems](https://stripe.com/blog/accessible-color-systems)