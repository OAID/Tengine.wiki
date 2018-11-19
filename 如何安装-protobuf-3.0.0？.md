how to install protobuf 3.0?
If you already installed other versions, remove them first:
> sudo apt-get autoremove libprotobuf-dev protobuf-compiler
  
To install protobuf from src, you need to install
> sudo apt-get install autoconf automake libtool

unzip 
> unzip protobuf-3.0.0.zip
> cd protobuf-3.0.0
      ./autogen.sh
      ./configure
      make
      make install
      ```
    - edit `~/.profil`, add `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib`,save
    - `source ~/.profile`
    - `protoc --version`  3.0.0