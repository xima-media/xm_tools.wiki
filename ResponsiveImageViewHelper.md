# What does it do?
This ViewHelper renders an _img_-Tag with _data-srcset_ attribute. This attribute contains paths to processed images for different widths. The ViewHelper also respects values for height and focuspoint.
The initial _src_ attribute contains an empty 1x1px image. Make sure to add javascript functionality to replace the value of the _src_ attribute by the appropriate value of the _data-srcset_ attribute!

This ViewHelper extends the Fluid ImageViewHelper. So most of the arguments are the same.

The special argument here is **sizes**. Here you can influence the way how the images are generated.
You can imagine three possible use cases:

## 1. The "normal" responsive behaviour

### Description

Images are taken as they are with their ratio and all of its content being always visible. For this use case you have to define only the width property within the **sizes** argument. You can define as many widths as you want for the different container widths within which the images are shown. A maximum of seven may be appropriate. Best practice is to define these values via Typoscript.

### Example Typoscript

````
lib.fluidContent {
    settings {
        image {
            responsiveSettings {
                width {
                    0 = 350
                    1 = 480
                    2 = 769
                    3 = 992
                    4 = 1200
                    5 = 1500
                    6 = 1920
                    7 = 2560
                }
            }
        }
    }
}
````

## 2. Images need a fixed aspect ratio

### Example

![SKD Ausstellungsliste](Images/SKD_Ausstellungsliste.png)

### Description

Sometimes images need a fixed ratio of width to height to meet the design requirements.

For this use case you specify an additional property within the sizes array: **ratio**.
The **ratio** property is a floating point number representing the desired aspect ratio, e.g. 1.5 for the ratio 3:2.

### Example Typoscript

````
plugin.tx_xmskdbasismodul.settings {
    xmTools.responsiveImage.sizes {
        listexhibition {
            ## Dauerausstellungen
            permanent {
                width {
                    0 = 260
                    1 = 320
                    2 = 380
                    3 = 420
                    4 = 485
                }
                ratio = 0.7626
                mode = c
            }
            ## Sonderausstellungen
            special < .permanent
            special.ratio = 1.5252
        }
    }
}
````

## 3. Different aspect ratios needed

### Example

Desktop:

![SKD Ausstellungsteaser Desktop](Images/Albertinum_Desktop.png)

Mobile:

![SKD Ausstellungsteaser Desktop](Images/Albertinum_Mobile.png)

### Description

Imagine an image that covers the whole viewport width on desktop and the width is much bigger than the height, e.g. 3:1. On mobile devices this image would be very small with the "normal" responsive image behaviour. In this case it may be better to show only a part of the original image. So in smaller viewports you want to show a fixed image height but cut off areas left and right of the image.

For this you can specify the **height** property of the sizes array. You can specify either one fixed height for all of the given widths or one height value for each of the width values (corresponding heights). The values for the heights can either be integers (pixel height) or the keyword "auto" which will preserve the aspect ratio of the original image and calculate the new height accordingly.

The **mode** property has to be set to "c", meaning the image has to be cropped to match the desired width and height.

The other possible value for **mode** would be "m", which means the original ratio of the image will be preserved. In this case the image will be resized to fit in a frame representing the specified width and height. That's obviously not what you want in this use case.

What gains importance here is the focus point. If you have installed **EXT:focuspoint** you can determine a point of the image that should always be visible and the image will be cropped accordingly.

### Example Typoscript:

````
plugin.tx_xmskdbasismodul.settings {
    xmTools.responsiveImage.sizes {
        museumheadimage {
            width {
                0 = 350
                1 = 480
                2 = 769
                3 = 992
                4 = 1200
                5 = 1500
                6 = 1920
                7 = 2560
            }
            height {
                0 = 400
                1 = 400
                2 = 400
                3 = 400
                4 = 500
                5 = auto
                6 = auto
                7 = auto
            }
            mode = c
        }
    }
}
````

## 4. Exclude Image Types (e.g. gifs)

Es kann vorkommen, dass bestimmte Dateien (.gif, .png, ...) durch den Viewhelper nicht berücksichtigt werden sollen.  Dafür kann die Typoscript Konfiguration der Extension um das Attribut 'dontRegenerateFileFormats' erweitert werden. Darin können als Komma separierte Liste alle Dateiformate angegeben werden, welche nicht beachtet werden sollen.

# General Notice regarding **animated .gif-Files**
Processed Images cannot be animated. If GIFs are processed, critical properties will be lost and an animation is no longer possible. To allow animated GIFs, they have to be added to the list of 'dontRegenerateFileFormats'. Keep in mind, that this will most likely break the layout in the frontend and adjustments must be made to the CSS.

# TypoScript Configuration

````
plugin.tx_xmtools {
    settings {
        viewHelpers {
            responsiveImage {
                dontRegenerateFileFormats = gif,_IMAGE-TYPES_
            }
        }
    }
}
````

# Tag Usage Example

````
{namespace xmTools = Xima\XmTools\ViewHelpers}
<xmTools:responsiveImage src="'NULL'"
        width="'NULL'"
        height="'NULL'"
        minWidth="'NULL'"
        minHeight="'NULL'"
        maxWidth="'NULL'"
        maxHeight="'NULL'"
        treatIdAsReference="'FALSE'"
        image="'NULL'"
        sizes="{settings.image.responsiveSettings}"
        crop = "'NULL'",
        absolute = "'FALSE'" />
````
