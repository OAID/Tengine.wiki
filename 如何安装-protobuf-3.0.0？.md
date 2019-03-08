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

because the link of google-mock is invalid now,
edit `autogen.sh` and modify
```bash
if test ! -e gmock; then
  echo "Google Mock not present.  Fetching gmock-1.7.0 from the web..."
  curl $curlopts -O https://googlemock.googlecode.com/files/gmock-1.7.0.zip
  unzip -q gmock-1.7.0.zip
  rm gmock-1.7.0.zip
  mv gmock-1.7.0 gmock
fi
```
to
```bash
if test ! -e gmock; then
  echo "Google Mock not present.  Fetching gmock-1.7.0 from the web..."
  curl -o gmock-1.7.0.zip https://codeload.github.com/google/googletest/zip/release-1.7.0
  unzip -q -d gmock gmock-1.7.0.zip
  rm gmock-1.7.0.zip
fi
```

configure & make:
> ./autogen.sh        
> ./configure    
> make    
> make install

set env variable:
> echo "export LD_LIBRARY_PATH=\\$LD_LIBRARY_PATH:/usr/local/lib" >> ~/.profile      
> source ~/.profile


check version
> protoc --version
  3.0.0