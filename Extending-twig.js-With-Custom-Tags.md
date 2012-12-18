Extending twig.js with new tag types is handled differently then filters or functions, since tags require access to the internal twig.js parsers. This means you have to do the extension through the `Twig.extends` function, which allows access to the internal Twig object.

```js
Twig.extends(function(Twig) {
    // In the context of this functions, Twig new refers to the internal Twig object.
    // this allows access to functionality that is normally not exposed.
    // The external Twig object is available as Twig.exports

    ... extend tags here ...
    Twig.exports.extendTag({...});
});
```

There are two different ways to use tags in twig.js: single tags, or sets of tags (ie. start/end tags).

To see examples of each type, you can take a look at this test:
https://github.com/justjohn/twig.js/blob/master/test/test.extends.js


***

TODO: inline examples from test js with additional implementation notes.