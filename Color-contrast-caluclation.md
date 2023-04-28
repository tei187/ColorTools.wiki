Color contrast refers to the difference between two colors in terms of their visibility and perception by the human eye. It is an important design element in visual communication and helps to ensure that important information is easily distinguishable from the background.

There are two types of color contrast: achromatic and chromatic. Achromatic color contrast refers to the difference in brightness between two colors, while chromatic color contrast refers to the difference in hue (i.e., the color of a color).

In general, achromatic color contrast is easier to achieve and is often sufficient for ensuring legibility. However, in some cases, it may be necessary to also consider chromatic color contrast to ensure that the differences between different colors are also easily distinguishable.

Overall, color contrast is an important consideration in design to ensure that information is clearly communicated and easy to read or understand.

<br>

## Application

```php
use tei187\ColorTools\Measures\HSL;

use tei187\ColorTools\Measures\HSL;

$swatch1 = new HSL;
$swatch1->setValues(46, 1, .5);

$swatch2 = new HSL;
$swatch2->setValues(46, .3, .2);

var_dump($swatch1->getContrast($swatch2));
// float(7.4096678210433)
```