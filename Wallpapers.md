# OI-Live wallpapers

One of the traditions associated with OI-Live is that every year has its own wallpaper watermarked with the OI logo.
Watermarking can be done for example using this script:

```
composite \( -background none -density 150 oi-logo.svg -resize 320x240 \) $image -gravity northeast -compose atop watermarked/${image%.*}.png
```

