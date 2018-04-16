# Traffic Light and Sign Detection

This project contains models and code for scene understanding focused on *Traffic Light* and *Sign Detection*. 

### Installation

Clone the repo and set it to your current dir

```
git clone https://github.com/wavelab/tls_detection.git
cd tls_detection
```

Set your `PYTHONPATH` to the slim dependency with
```
# from project root
export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
```
You can place this in your ./bashrc to avoid having to set this each time you login.

Tensorflow must be install and a few other libraries need to be installed:

```
# For CPU
pip install tensorflow
# For GPU
pip install tensorflow-gpu

sudo apt-get install protobuf-compiler python-pil python-lxml
sudo pip install pillow
sudo pip install matplotlib
```

Next, compile the protobuf files using

```
make build-protos
```

To make sure the object_detection dependency is stable and working run

```
make test
```

### Project Structure

 * `object_detection/` contains a fork from Google's Object Detection API [**538f89c**]
 * `slim/` contains models from the Tensorflow models project
 * `data/` contains any datasets related to sign and traffic light detection
 * `models/` contains checkpoints and model weights
 * `results/` contains visualizations, plots and other model results

### Dependencies used to make this:

* [tensorflow/tensforflow](https://github.com/tensorflow/tensorflow) as the main framework
* [tensorflow/models(538f89c)](https://github.com/tensorflow/models/tree/538f89c4121803645fe72f41ebfd7069c706d954) for running baselines and running experiments
