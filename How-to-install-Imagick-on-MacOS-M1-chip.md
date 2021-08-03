Source: https://postsrc.com/posts/how-to-install-imagick-on-macos-system


If you are using macOS M1 and PHP version 7 or 8 and having some issues, do run the command below one at a time. Do specify your own PHP version below otherwise, it won't be able to symlink the file.

```
# install pcre2
brew install pcre2

# symlink the required file
ln -s /opt/homebrew/Cellar/pcre2/10.37/include/pcre2.h /opt/homebrew/Cellar/php/8.0.6_1/include/php/ext/pcr
```

Install Imagick directly from the source, make sure to run the command one line at a time.

```
git clone https://github.com/Imagick/imagick

cd imagick

phpize && ./configure

make

make test

make install
```

Once it's installed, edit your php.ini file and add the line extension="imagick.so". Finally, restart your PHP with the command below.

```
brew services restart php
```