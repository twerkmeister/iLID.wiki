## python depencies in pip
```
pip install -r requirements.txt
```

## Other python dependencies
### opencv
Make sure you have opencv and it's python bindings installed

[Manual for Ubuntu](http://www.pyimagesearch.com/2015/06/22/install-opencv-3-0-and-python-2-7-on-ubuntu/)
### python-speech-features
https://github.com/jameslyons/python_speech_features
```
git clone https://github.com/jameslyons/python_speech_features
cd python_speech_features
python setup.py build
python setup.py install
```

### tensorflow 
For CPU-only version
```
$ pip install https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.5.0-cp27-none-linux_x86_64.whl
```
For GPU-enabled version (only install this version if you have the CUDA sdk installed)
```
$ pip install https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow-0.5.0-cp27-none-linux_x86_64.whl
```

## Spark
download spark source package and unzip, change to unzipped folder
```
export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=512M -XX:ReservedCodeCacheSize=512m"
build/mvn -DskipTests clean package
```