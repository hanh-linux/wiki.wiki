## Advanced:Linux From Scratch:`pacman` 6.0
#### Requirements for `pacman` 6.0
> This is not recommended due to an unexpected error while compiling `pacman`
>
Install `libffi`, `Python`, `ninja` and `meson` to `/tools` as `make` dependencies 
##### `libffi`
``````````
./configure --prefix=/tools --disable-static 
make
make install
``````````
##### `Python`
``````````
./configure --prefix=/tools --enable-shared --with-ensurepip=yes ## for setup_tools and its dependencies
make 
make install
``````````
##### `ninja`
``````````
python3 configure.py --bootstrap
install -vm755 ninja /tools/bin/
``````````
##### `meson`
``````````
python3 setup.py build
python3 setup.py install --root=dest
cp -rv dest/tools/* /tools/
``````````
##### `pacman` 6.0
> An error happened when building `libalpm.so` related to `/usr/lib/libarchive.a`.
>
``````````
meson --prefix=/usr \
--buildtype=plain   \
-Ddoc=disabled        \
-Ddoxygen=disabled     \
-Dscriptlet-shell=/usr/bin/bash \
-Dldconfig=/usr/bin/ldconfig    build
meson compile -C build
meson install -C build
``````````