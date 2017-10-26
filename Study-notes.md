## linux convert命令 
>http://www.cnblogs.com/robben/p/4315123.html

## LFW Labeled Faces in the Wild
>http://vis-www.cs.umass.edu/lfw/

## Issues
### NotFoundError (see above for traceback): Key discriminator/d_bn0/beta not found in checkpoint 
>https://github.com/bamos/dcgan-completion.tensorflow/issues/51

根据@yfor1008的解决方案，成功处理上面的问题。

### execute this commend:
./openface/util/align-dlib.py data/dcgan-completion.tensorflow/data/your-dataset/raw align innerEyesAndBottomLip data/dcgan-completion.tensorflow/data/your-dataset/aligned --size 64
* 问题：No mpdel name 'openface'：
  解决：
    1. import sys
    2. sys.path.append("/home/cat/git_file/openface/")

* 问题：No mpdel name 'dlib'：
  解决：sudo pip3 install dlib
* 执行上面命令失败，出现下面问题。
  * 1.error: Cannot find cmake, ensure it is installed and in the path.
    You can install cmake on Ubuntu using `sudo apt-get install cmake`.
    解决：sudo aptitude install cmake
  * 2.Boost python library not found.
    解决：sudo aptitude install libboost-python-dev

