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
### Dataset

LINK: https://hci.iwr.uni-heidelberg.de/node/6132

### Create TF Record

1) Place all images under data/steven/bosch/rgb/test and data/steven/bosch/rgb/train
2) Ensure that the test.yaml and train.yaml have relative paths not online absolute paths - test.yaml relative path should be in repo
3) Modify the flags in file under /tools named create_bosch_test_tf_record: Path to input YAML, Path to Input Data images, Path to output TFRecord

### Train Network

1) Modify config file in config/bosch/faster_rcnn_resnet50_final.config: change fine tune point to latest up to date model which can be found in link: https://drive.google.com/open?id=1k6H2d2mhPi_evr2L1C9mZt4DlJTT4vwA, train tf record w/ labels, eval tf record w/ labels, 

### Export Frozen Inference Graph
CMD: python export_inference_graph.py --input_type image_tensor --pipeline_config_path /home/steven/tld/me640tld/tls_detection/config/bosch/faster_rcnn_resnet50_final.config --trained_checkpoint_prefix /data/steven/trainingMar19_1703/model.ckpt-91000 --output_directory ../infer

### Apply on System Integration Code
1) Use code in folder tl_detector to use exported frozen inference graph on system integration code


### Project Structure
 * `object_detection/` contains a fork from Google's Object Detection API [**538f89c**]
 * `slim/` contains models from the Tensorflow models project
 * `data/` contains any datasets related to sign and traffic light detection
 * `models/` contains checkpoints and model weights
 * `results/` contains visualizations, plots and other model results

### Dependencies used to make this:

* [tensorflow/tensforflow](https://github.com/tensorflow/tensorflow) as the main framework
* [tensorflow/models(538f89c)](https://github.com/tensorflow/models/tree/538f89c4121803645fe72f41ebfd7069c706d954) for running baselines and running experiments
