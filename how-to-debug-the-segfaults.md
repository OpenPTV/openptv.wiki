Mac users can download the Mac version of [Electric Fence](http://elinux.org/Electric_Fence) here [memory debuggers](http://lh3lh3.users.sourceforge.net/memdebug.shtml), see at the bottom the compressed folder [bz2](http://lh3lh3.users.sourceforge.net/download/efence_mac-2.1.13.tar.bz2) 
after expanding, probably best to change the installation library (at least that's what I had to do on my Mac: 

     open `Makefile` and change  line 8 to: 

`LIB_INSTALL_DIR= /usr/local/lib`

Then it's just 

`sudo make`

that did the installation for me. 

then I could compile with the memory debugger as it's suggested: 

```   
    cd liboptv  
    mkdir build && cd build  
    cmake --DCMAKE_BUILD_TYPE=Debug ../  
    make verify  
    sudo make install
```