how to install protobuf 3.0?
If you already installed other versions, remove them first:
> sudo apt-get autoremove libprotobuf-dev protobuf-compiler
  
To install protobuf from src, you need to install:
> sudo apt-get install autoconf automake libtool

download source code:
> wget https://github.com/protocolbuffers/protobuf/archive/v3.0.0.zip -O protobuf-3.0.0.zip

unzip:
> unzip protobuf-3.0.0.zip       
> cd protobuf-3.0.0

configure & make:
> ./autogen.sh        
> ./configure    
> make    
> make install

set env variable:
* edit `~/.profile`, add `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib`,save
> source ~/.profile


check version
> protoc --version
  3.0.0