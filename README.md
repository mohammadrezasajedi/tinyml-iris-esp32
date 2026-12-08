TinyML Iris Classifier for ESP32
This project classifies Iris flowers as setosa, versicolor, or virginica on an ESP32. A Keras model is trained on the scikit-learn Iris dataset, exported to TensorFlow Lite, and embedded in the firmware for inference with TensorFlow Lite Micro.
Project structure
Directory	Contents
tinyml-iris/	Python training, conversion, and test scripts, exported models, and scaler parameters
tinyml-iris-esp32/	Arduino firmware, embedded model header, and PlatformIO and Wokwi configuration


Build and simulate
1. Open tinyml-iris-esp32/ in VS Code with the PlatformIO and Wokwi extensions.
2. Run PlatformIO: Build to generate the firmware files used by Wokwi.
3. Start the Wokwi simulator and wait for READY.
4. Send four comma-separated measurements, in centimeters, followed by a newline. The order is sepal length, sepal width, petal length, and petal width.
   5.1,3.5,1.4,0.2
The firmware standardizes the measurements and prints the three class scores and predicted species over the serial connection.
Train and export the model
From the repository root, run these commands in a Python environment with TensorFlow support.
cd tinyml-iris
python3 -m pip install tensorflow scikit-learn numpy
python3 train.py
python3 convert_tflite.py
python3 convert_header.py
To deploy a newly trained model, copy the regenerated include/iris_model.h to tinyml-iris-esp32/include/. Run python3 print_scaler.py from the Python project directory and update the firmware's IRIS_MEAN and IRIS_SCALE arrays to match the fitted scaler before rebuilding.
