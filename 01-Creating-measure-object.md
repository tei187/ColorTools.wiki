## New instance

First you should define an object corresponding to the values you want to use. All the available objects fall under the `tei187\ColorTools\Measures\` namespace.

```php
use tei187\ColorTools\Measures\xyY;
use tei187\ColorTools\Measures\XYZ;
use tei187\ColorTools\Measures\LCh;
use tei187\ColorTools\Measures\LCh_uv;
use tei187\ColorTools\Measures\Luv;
use tei187\ColorTools\Measures\Lab;
use tei187\ColorTools\Measures\RGB;
use tei187\ColorTools\Measures\HSL;
use tei187\ColorTools\Measures\HSV;

$xyY    = new xyY();    // xyY
$XYZ    = new XYZ();    // XYZ
$LCh    = new LCh();    // LCh(ab)
$LCH_uv = new LCh_uv(); // LCh(uv)
$Luv    = new Luv();    // Luv
$Lab    = new Lab();    // Lab
$RGB    = new RGB();    // RGB
$HSL    = new HSL();    // HSL
$HSV    = new HSV();    // HSV
```

## Parameters

For the sake of conversion algorithms, all available models are divided into two groups: device dependent and independent models. Device independent models include xyY, XYZ, Lab, Luv, LCh(ab), LCh(uv). Device dependent models include RGB, HSL\*, HSV\*. In constructors for classes of both types, the first argument is always the appropriate values to the model, while the second argument will be the illuminant (by default D65) for device independent models and RGB primaries (by default sRGB) for device dependent models. Device independent models also use the third argument, being standard observer angle (by default 2 degrees).

---

_\* technically, HSL & HSV can be both kinds, however due to easier abstraction and conversion through RGB, in this package they are assumed to be device dependent._

### Device independent model
```php
use tei187\ColorTools\Measures\Lab;

# Creating Lab object with:
# - values L:63.12, a:-3.12, b:3.31
# - D50 illuminant
# - 10 degree standard observer
$Lab = new Lab([ 63.12, -3.12, 3.31 ], 'D50', 10);
```

### Device dependent model
```php
use tei187\ColorTools\Measures\RGB;

# Creating RGB object with:
# - values: #c7fe00
# - primaries: Adobe RGB 1998
$RGB = new RGB("#c7fe00", 'AdobeRGB1998');
```