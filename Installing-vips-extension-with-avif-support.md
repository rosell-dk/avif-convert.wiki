### Step 1: Install the vips library - minimum version: 8.9.0
Vips started supporting avif in version 8.9.0 [1](https://github.com/libvips/libvips/issues/1364)

This probably means you cannot simply use the version from your package manager.

For install instructions, check the [vips library github page](https://github.com/libvips/libvips/)


### Step 2: Install the vips extension

```
sudo pecl install vips
```
&ndash; And add the following to the relevant php.ini: 
```
extension=vips
```

(or `extension=vips.so` if you are in older PHP)

The vips extension is btw [also on github](https://github.com/libvips/php-vips-ext):

