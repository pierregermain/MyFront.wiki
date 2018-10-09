# Remove Aria Hidden

```
  ////////////////////////////////////////////////
  // Accessibility: Remove Aria Hidden (Slick Bug)
  // JS Mutation Observer
  ////////////////////////////////////////////////

  var MutationObserver = window.MutationObserver || window.WebKitMutationObserver || window.MozMutationObserver;
  var slide = document.querySelector('.slick-current');

  var slideObserver = new MutationObserver(function(mutations) {
    mutations.forEach(function(mutation) {
      if (mutation.type == "attributes") {
        if (mutation.target.getAttribute('aria-hidden') == "true") {
          // Remove Aria Hidden to all slides
          jQuery('.class-where-we-want-to-remove-aria-hidden').removeAttr('aria-hidden');
        }
      }
    });
  });
  // Listen to attribute changes of type aria-hidden
  slideObserver.observe(slide, {
    attributes: true,
    attributeFilter: ['aria-hidden']
  });
```