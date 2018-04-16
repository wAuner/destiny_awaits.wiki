Below are the steps to develop the detection module:

1) git clone https://github.com/stevendae/tl_detector.git
2) cd tls_detection
3) # from project root
   export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
4) # For CPU
pip install tensorflow
# For GPU
pip install tensorflow-gpu

sudo apt-get install protobuf-compiler python-pil python-lxml
sudo pip install pillow
sudo pip install matplotlib
5) make build-protos
6) To make sure the object_detection dependency is stable and working run: make test
7) Download the Bosch Traffic Light Dataset: 