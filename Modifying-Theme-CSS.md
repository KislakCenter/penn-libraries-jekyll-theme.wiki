


# Customizing CSS

To change the CSS which defines the look and feel of the Jekyll site you can edit the colors and fonts defined in the main css file `theme.css`. The `theme.css` file is located in `/css/theme.css`. You should not edit the `bootstrap.min.css` or `syntax.css` files.

Basic changes can be handled by simply editing the css variables that are located at the top of the `theme.css` file. For information about css variables please see refer to the MDN web doc [Using CSS custom properties (variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

We have provided information and resources for changing the theme's font, colors, and code syntax styling. If you would like to make any additional changes but, do not have any prior experience with CSS we recommend consulting the MDN Web Doc [Debugging CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Debugging_CSS)


### Changing Fonts
There are two fonts in use in the Jekyll site they both occur in the `theme.css` file.  

```
.navbar {
  font-family: "Gentium Basic",serif; /* defines navbar  font */
}
```

```
:root {
  --theme-textfont: 'Open Sans',serif; /* text and headings font */
  ...
}
```
If you are unfamiliar with adjusting the font-family used in a CSS file please refer to this [w3school documentation](https://www.w3schools.com/css/css_font.asp)


### Changing Colors
All theme colors are defined as CSS variables at the top of the file. If you would like to edit the colors used in the site, you can edit the hex code which defines the color directly at the top so you do not need to find all uses of the variable.  

The colors are defined using the [UPenn style guide colors](https://home.www.upenn.edu/about/styleguide). The main colors used in the file are denoted by '-primary' in the variable name. 

Here is an example of what the top of the theme.css file could look like:
```
:root {
  --theme-textfont: 'Open Sans',serif;
  --theme-blue-primary: #01256e;
  --theme-red-primary: #95001a;
  --theme-yellow-primary: #f2c100;
  --theme-orange-primary: #c35a00;
}
```
When choosing theme color is it important to consider color contrast ratios (see:[WebAIM Color Contrast Checker](https://webaim.org/resources/contrastchecker/)).


### Changing Syntax Styling
The css file `syntax.css` defines the syntax styling of code blocks in the Jekyll site. We are using a WCAG AA compliant [colorful.css theme](https://github.com/mpchadwick/pygments-high-contrast-stylesheets/blob/gh-pages/colorful.css). To view demos of other WCAG AA compliant syntax style sheets and access their source code please refer to: https://maxchadwick.xyz/pygments-high-contrast-stylesheets/.


#### TODO: 
- [ ] Explain how to figure out to change CSS for a specific element
- [x] Font section
- [x] syntax.css

### Web Accessibility tools
- [WebAIM Color Contrast Checker](https://webaim.org/resources/contrastchecker/)  
- [Tanaguru Contrast Finder](https://contrast-finder.tanaguru.com/) -- good for recommending better colors  
- [WAVE Browswer Extensions](https://wave.webaim.org/extension/)  
- For more information about Web Accessibility best practices please see [Web Accessibility Best Practices](https://upenn-libraries.github.io/Accessibility/) 


***
*Resources*
- [UPenn Style Guide Color](https://home.www.upenn.edu/about/styleguide-color-type) 
- [CSS Variable](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) 
- [Designing Accessible Color Systems](https://stripe.com/blog/accessible-color-systems)
- [CSS Selector Reference](https://www.w3schools.com/cssref/css_selectors.asp)