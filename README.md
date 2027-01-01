Hello 😄

## About me

I am currently in the Master of Computer Science program at Boston University.
I graduated from UMass Lowell in 2025 with a Bachelor of Science in Computer Science with a minor in Mathematics. 
During my time at UMass Lowell, I was a part of the Human-Robot Interaction Lab in 2022-2023
and Dr. Anitha Gollamudi's research group on machine learning security in 2024 and 2026.

## Previous research projects:

### OpenFHE-NN
*UMass Lowell Programming Languages Lab 2026*

Skills: Python, C++, Numpy, Pytorch, FHE/OpenFHE, Parallel Processing, LLM

A PyTorch-like library for machine learning inference over
fully homomorphically encrypted (FHE) data built on OpenFHE.
I used this library to convert Nanochat,
a lightweight sister of GPT-2,
and perform encrypted inference of the transformer layers.
I forked OpenFHE-numpy to implement tensor tiling,
reducing the size and number of required encryption keys
for matrix multiplication of large encrypted tensors.
The source code for OpenFHE-NN is not yet publicly available,
but my OpenFHE-numpy extensions are.

[Technical report](pdfs/OpenFHE-NN.pdf) |
[OpenFHE-numpy fork](https://github.com/tsunami935/openfhe-numpy/tree/bui-block-tensor)

---

### Encrypted Machine Learning
*UMass Lowell Programming Languages Lab 2024*

Skills: Python, Rust, Numpy, FHE/TFHE-rs, Adversarial Machine Learning, Model Inversion

In 2024, I researched adversarial machine learning via model inversion attacks
and explored machine learning over FHE data as a possible defense.
I extended AIJack, an adversarial machine learning library,
with an implementation of a black box MI-Face attack.
I also extended the Rust ndarray library to support linear algebra
operations over FHE data.
I created a linear regression demo using TFHE-rs and
created TFHE-ML, a library for training and evaluating
linear neural networks over FHE data in Rust.
The source code for TFHE-ML is not currently publicly available.

[Technical report](pdfs/Encrypted%20Machine%20Learning%20report.pdf) |
[AIJack fork](https://github.com/tsunami935/AIJack) |
[Linear regression with TFHE-rs](https://github.com/nbui-uml/tfhe-rs-linreg) |
[Rust ndarray TFHE extension](https://github.com/nbui-uml/ndarray_tfhe)

---

### Computer Vision and Object Manipulation with Spot
*UMass Lowell Human Robot Interaction Lab 2022*

Skills: Python, C++, TensorFlow, OpenCV, Computer Vision, Robotics, ROS, Operating System

Through UMass Lowell's Immersive Scholars program,
I researched computer vision in robotics at the UML Human Robot Interaction Lab.
I created a procedure for Spot to identify tools in dynamic environments,
navigate and grasp the tools, and determine the orientation of the tool in its hand using a combination of machine learning and traditional computer vision techniques.
Additionally, I added Spot's vision sensors to the SpotROS library,
allowing Spot's cameras to be accessed in a ROS environment,
with an RVIZ plug-in demonstrating the new features.

[Immersive Scholars presentation](pdfs/Immersive%20Scholars%202022%20Presentation.pdf) |
[Immersive Scholars project source code](https://github.com/tsunami935/spot_screwdriver) |
[SpotROS extensions with RVIZ plug-in](https://github.com/uml-robotics/spot_ros/tree/rqt-manipulation-plugin)

#### For fun:
A demo made using the Boston Dynamics Spot Choreography SDK where Spot does the Chika dance.

<iframe width="560" height="315" src="https://www.youtube.com/embed/UZwksoiLYLI?si=vsc337RNSr96m1Ed" allowfullscreen></iframe>

---

## Coursework and Personal Projects
<!-- Graphics -->
### Graphics: Raymarcher with Phong Shading
Skills: Python, OpenGL, GLSL, Shaders

For my final project in Graphics,
I created a raymarcher with Phong shading in OpenGL 
using signed distance functions (SDF) for primitive shapes.
I also used bump and normal mapping to
model sine waves on a surface.

<iframe width="560" height="315" src="https://youtube.com/shorts/hi5A-0Pt7zw?feature=share" allowfullscreen></iframe>

[Source code](https://github.com/tsunami935/raymarcher)

---

<!-- NLP -->
### Natural Language Processing: Sarcasm Detection
Skills: Python, PyTorch, Numpy, NLP

For my final project in Natural Language Processing,
I explored and compared the performance of Naive Bayes and LSTM models,
with and without word embeddings,
for the task of sarcasm detection in newspaper headlines.

[Source code](https://github.com/tsunami935/nlp-sarcasm-detection)

---

<!-- Bean Bot -->
### Discord Music Bot: Bean Bot
Skills: Python, API, Parallel Processing

A Discord Bot to play music in voice calls,
supporting multiple servers asynchronously.

[Source code](https://github.com/tsunami935/Discord-Bean-Bot)