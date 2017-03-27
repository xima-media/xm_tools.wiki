# Media
## EmbedUrlViewHelper
@todo Describe

# Object

## ArrayElementViewHelper
This ViewHelper returns an array element by key.
```html
{namespace xmTools = Xima\XmTools\ViewHelpers}
<xmTools:object.arrayElement array="{array}" key="{key}" variableName="myValue">
    {myValue}
</xmTools:object.arrayElement>
```


## ArrayExplodeViewHelper
This ViewHelper explodes an array by given delimiter. It ist basically equal to PHP explode().
```html
{namespace xmTools = Xima\XmTools\ViewHelpers}
<f:for each="{xmTools:object.ArrayExplode(delimiter:',',string:someString)}" as="item">
    {item}
</f:for>
```

## ArrayImplodeViewHelper
This ViewHelpers implodes an array with given glue. It is basically equal to PHP implode(). If array items are array themselves a key ($functionOrKey) can be specified. If array items are objects a function to retrieve a certain value for the implode can be specified ($functionOrKey).
```html
{namespace xmTools = Xima\XmTools\ViewHelpers}
<xmTools:object.ArrayImplode glue=", " array="{someArray}", functionOrKey="string|int">
```

# GetCategoriesViewHelper
@todo Describe

# ResponsiveImageViewHelper
@todo Describe