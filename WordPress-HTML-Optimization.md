Advanced HTML optimization toolkit. Minify, code optimization, search & replace, strip comments and more.

* [Documentation](https://github.com/o10n-x/wordpress-html-optimization/tree/master/docs)
* [Description](https://github.com/o10n-x/wordpress-html-optimization#description)
* [Version history (Changelog)](https://github.com/o10n-x/wordpress-html-optimization/releases)
* [About WordPress WPO Collection](https://github.com/o10n-x/wordpress-html-optimization#wordpress-wpo-collection)

## Description

This plugin is a toolkit for advanced HTML code optimization.

The plugin provides in a complete solution for HTML optimization including HTML minification, selective removal of comments and search & replace.

### Multiple minifiers and custom minifier

The plugin provides the option to minify HTML code using multiple HTML minifiers including [Minify's HTML.php](https://github.com/mrclay/minify/) (PHP), [HtmlMin](https://github.com/voku/HtmlMin) (based on PHP 7 [symfony/css-selector](https://github.com/symfony/css-selector)) and the option to use a custom minifier using a WordPress filter that enables to use any solution, including a Amazon Lambda or Google Cloud function with Node.js based HTML optimization software. 
 
![HTML Optimization](https://github.com/o10n-x/wordpress-html-optimization/blob/master/docs/images/html-code-optimization.png)

### HtmlMin configuration

HtmlMin minifier provides many options for tuning the quality of the code minification.

![HtmlMin config](https://github.com/o10n-x/wordpress-html-optimization/blob/master/docs/images/htmlmin-php7.png)

#### Custom minifier

<details/>
  <summary>Show custom minifier example</summary>

```php
/* Custom HTML minifier */
add_filter('o10n_html_custom_minify', function ($HTML) {

    // apply html optimization
    exec('/node /path/to/optimize-html.js /tmp/html-source.html');
    $minified = file_get_contents('/tmp/output.html');

    // alternative
    $minified = HTMLCompressor::minify($HTML);

    return $minified;

});
```
</details>

### Link Optimization

The plugin provides advanced HTML link (`<a href>`) optimization that includes a MutationObserver innovation to capture and optimize script injected links. This solution enables to add `rel=noopener` to links to achieve a perfect Google Lighthouse score. 

A JSON config filter enables to add, rename or remove attribute and classes, modify `href` and to apply a CDN with CDN mask.

![Link Optimization](https://github.com/o10n-x/wordpress-html-optimization/blob/master/docs/images/link-optimization.png)

### Image Optimization

The plugin provides advanced HTML image (`<img>`) optimization.

A JSON config filter enables to add, rename or remove attributes and classes, modify `src` and `srcset` and to apply a CDN with CDN mask.

![Image Optimization](https://github.com/o10n-x/wordpress-html-optimization/blob/master/docs/images/image-optimization.png)

Additional features can be requested on the [Github forum](https://github.com/o10n-x/wordpress-html-optimization/issues).