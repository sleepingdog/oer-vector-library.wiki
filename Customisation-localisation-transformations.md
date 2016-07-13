# Customisation/localisation transformations

## Initial XML document

The initial XML document will be the SVG saved from Adobe Illustrator (or similar tool) using the advised settings. In our library examples (OVL-Set-Cricketers.svg, OVL-Set-Rollergirls.svg) these will include person views (such as front, back, right, left) and various other items.

## Transformations used to prepare a set for publication

The XSLT transformations are applied in the following order, the output of one transformation becoming the input to the next. The descriptions (taken from inline comments) are indicative but may depart from actual as work progresses.

1. ai-to-svg-person-front.xslt ("Takes Open Educational Resources vector graphics library template SVG exported from Adobe Illustrator and produces composite person characters with jointed components (head, limbs) attached.") outputs composed.svg in project.
2. svg-person-reflections.xslt ("Takes Open Educational Resources vector graphics library template SVG exported from Adobe Illustrator and adds reflected left side components to person characters based on their right side") outputs reflected.svg in project. This is less useful than I originally anticipated, due to difficulty of posing reflected components independently of their masters.

## Transformations used on live SVG pictures in a VLE or similar online environment

These XSLT transformations would be run server-side, accepting user parameters, on actual SVG graphics like scene-composed-ink.svg in the examples.

3. svg-person-replacement.xslt ("Copies a SVG document, replacing any matches of person components it finds from a second SVG document.") takes an alternate set location as a parameter outputs replaced.svg. This would be used in the live VLE on SVG pictures created with the library tools (containing replaceable objects).
4. svg-object-class-treatment.xslt ("Copies a SVG document, removing or transforming selected classes of objects.") takes true|false class parameters (like alcohol or meat) outputs classtreated.svg in the project.