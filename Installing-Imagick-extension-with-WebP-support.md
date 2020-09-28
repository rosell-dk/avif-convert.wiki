I HAVE NOT succeeded this yet!

Here is a (rather old) install guide to try:
https://medium.com/@eplt/5-minutes-to-install-imagemagick-with-heic-support-on-ubuntu-18-04-digitalocean-fe2d09dcef1


## Ubuntu 20.04
The process is similar to [Installing Imagick extension with WebP support](https://github.com/rosell-dk/webp-convert/wiki/Installing-Imagick-extension-with-WebP-support).

Imagick uses *libheif* rather than *libavif*.

I HAVE NOT succeeded this yet!
The only "guide" I have found is this: https://github.com/ImageMagick/ImageMagick/issues/1432

Here is my attempt so far:

1. Install libheif and libaom
```
sudo apt-get install libheif-dev libaom-dev libjpeg-dev libpng-dev
```

2. Check that libheif is working
./heif-enc example-1.jpeg -A -o example.avif

heif-enc is not in path...


3. Compile imagemagick from source, configured with heif
```
sudo apt-get update
sudo apt build-dep imagemagick
wget https://imagemagick.org/download/ImageMagick.tar.gz
tar xvzf ImageMagick.tar.gz
cd into the dir
./configure --with-heic=yes   
# PS: If you also want webp, also use this flag: --with-webp=yes
# PPS: If you also want vips, also turn on the --with-modules flag 
#      (see https://github.com/libvips/libvips/issues/343 and https://github.com/libvips/libvips/issues/418)
sudo make
sudo make install
sudo ldconfig /usr/local/lib
sudo identify -version   # to check if installed ok
make check  # optional run in-depth check
identify -list format | grep AVIF  # It should print a line
```


## links

### libheif
https://github.com/strukturag/libheif


### libvmaf
https://github.com/Netflix/vmaf/blob/master/libvmaf/README.md
https://askubuntu.com/questions/1225195/meson-build-error-modulenotfounderror-no-module-named-mesonbuild
https://ottverse.com/vmaf-ffmpeg-ubuntu-compilation-installation-usage-guide/
https://github.com/Netflix/vmaf
https://github.com/Netflix/vmaf/blob/master/resource/doc/VMAF_Python_library.md
https://github.com/yash1994/Build-FFmpeg-with-libvmaf
