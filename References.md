# Resources and references

#### Image view configuration

Make imageView resize its contents to fit its size while keeping aspect ratio:

Removing the fit and the centerInside. Next you need to add the following lines to the ImageView in your XML

```
android:scaleType="fitStart"
android:adjustViewBounds="true"
```

Source: http://stackoverflow.com/questions/21889735/resize-image-to-full-width-and-variable-height-with-picasso