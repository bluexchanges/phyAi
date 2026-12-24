## **Self-Supervised Learning and 4 Related Approaches**

[Tiếng Việt](Readme.md)

### **I. Introduction**
Deep learning models need a lot of data, but **labeled data** is often scarce and costly to annotate by hand. **Unlabeled data**, meanwhile, is abundant and grows every day. The question is how to use this supply of images and videos.

Learning approaches differ mainly in how they use these two types of data.

![Labeled data and unlabeled data](assets/00-labeled-vs-unlabeled.png)

### **II. Overview of Learning Approaches**
### 1. Supervised Learning
Supervised learning is a familiar approach and the most widely used. It uses only **labeled data**: each image has a label assigned by a person. The model makes a prediction, compares it with the label, and updates its weights to reduce the error.

[![Supervised learning: block diagram](assets/Supervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F01-supervised-diagram.drawio)

**Example:**

![Supervised learning: example](assets/01-supervised-example.png)

**Data:** This often works well with enough labels, but annotating every image takes effort, and unlabeled images remain unused.

### 2. Unsupervised Learning
Unsupervised learning uses only **unlabeled data**. With no answers provided, the model looks for similarities in the data.

It finds which images belong together rather than naming the objects. Two common approaches are **clustering** (grouping similar data, as in K-means) and **dimensionality reduction** (compressing data while retaining its main information, as in PCA).

[![Unsupervised learning: block diagram](assets/Unsupervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F02-unsupervised-diagram.drawio)

**Example:**

![Unsupervised learning: example](assets/02-unsupervised-example.png)

**Data:** No manual labeling is needed, but the groups may not be what we want: the model might group images by fur color or background instead of separating cats from dogs.

### 3. Semi-supervised Learning
Semi-supervised learning uses a small amount of **labeled data** together with a large amount of **unlabeled data**. The unlabeled portion helps the model learn when labeled examples are limited.

Training on too few labeled images can lead to **overfitting**: the model memorizes irrelevant details, such as the setting, and performs poorly on new images.

One common method is to generate **pseudo-labels** for unlabeled images, then select confident predictions for further training.

[![Semi-supervised learning: block diagram](assets/semi-supervised-learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F03-semi-supervised-diagram.drawio)

**Example:** If the labeled images show only dogs on grass and cats indoors, the model may learn that “grass means dog.” It would then classify a cat in a garden as a dog. We let it predict labels for more unlabeled images: keep images it identifies as dogs with 97% confidence, and discard those with only 55%. Seeing cats and dogs in different settings helps the model rely less on the background.

![Semi-supervised learning: example](assets/03-semi-supervised-example.png)

**Data:** Labeled data guides the model; unlabeled data adds more training cases. Retaining incorrect pseudo-labels reinforces the model's errors.

### 4. Weakly-supervised Learning
Weakly-supervised learning reduces annotation costs by using **imperfect labels**. Instead of carefully labeling every image, we use hashtags, filenames, search keywords, or simple rules. This produces many labels at a low cost, but they may be incomplete, coarse, or wrong. There are three forms [1]:

| Form of supervision | Label information | Example |
|---|---|---|
| Incomplete | Only part of the data is labeled | Out of 1,000 images, only 50 have “cat” or “dog” labels |
| Inexact | Labels provide only general information | An image is labeled “pet,” without specifying cat or dog |
| Inaccurate | Some examples have incorrect labels | A dog image is labeled “cat” |

[![Weakly-supervised learning: block diagram](assets/Weakly_supervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F04-weakly-supervised-diagram.drawio)

**Example:** Using hashtags as labels for web images is quick and inexpensive, but a dog image might carry #cat. The cleaning step removes this incorrect label and keeps reliable labels for training.

![Weakly-supervised learning: example](assets/04-weakly-supervised-example.png)

**Data:** We label unlabeled data at a low cost, at the expense of label quality. Incomplete supervision is close to semi-supervised learning in Section 3. The other two forms use **many labels that may be wrong**, whereas semi-supervised learning has **few but correct labels**.

### 5. Self-supervised Learning
The approaches above use external labels or learn without provided answers. Self-supervised learning **creates targets from the data itself**.

We hide or change part of the data and ask the model to predict it. The target comes from that operation, so no manual annotation is needed. This is called a **pretext task**. After training, we keep the **backbone** for the task we actually care about.

[![Self-supervised learning: block diagram](assets/Self-supervised-learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F05-self-supervised-diagram.drawio)

**Example:** Rotate unlabeled cat and dog images by 0°, 90°, 180°, or 270° and ask the model to predict the angle. We already know the answer because we applied the rotation. To answer correctly, the model must recognize heads, ears, and legs, and their usual positions. A small set of labeled images then helps it learn to distinguish cats from dogs.

![Self-supervised learning: example](assets/05-self-supervised-example.png)

**Data:** The two types of data are used in **two separate stages**: unlabeled data first for feature learning, followed by labeled data for a specific task.

### 6. Comparison

| Criterion | Supervised | Unsupervised | Semi-supervised | Weakly-supervised | Self-supervised |
|---|---|---|---|---|---|
| **Labeled data** | A large amount needed | Not used | A small amount needed | Many coarse or incorrect labels | Only a small amount needed in stage 2 |
| **Unlabeled data** | Not used | All used | A large amount used | Used to create weak labels | A large amount used in stage 1 |
| **Label source** | Human annotation | No labels | A few human labels; the model predicts the rest | Hashtags and keywords | Generated from the data itself |
| **Output** | Labels for new images | Groups without names | Labels for new images | Labels for new images | A reusable backbone, followed by labels for new images |
| **Annotation effort** | High | None | Low | Low | Stage 1: none. Stage 2: low |
| **Strength** | Often accurate with enough labels | No labels needed | Uses unlabeled images | Many labels at a low cost | Learns from large datasets and transfers to multiple tasks |
| **Limitation** | Labeling takes time and money | Groups may not match what we want | Incorrect pseudo-labels lead to incorrect learning | Incorrect labels lead to incorrect learning | Requires a suitable pretext task |

In the first stage, self-supervised learning **has targets to learn from**, as supervised learning does, but **does not need human annotation**, as in unsupervised learning. The learning signal comes from the **pretext task**.

### **III. Pretext Tasks in Self-supervised Learning**
### 1. What Is a Pretext Task?
A pretext task is an auxiliary problem whose answer can be generated automatically. Its purpose lies in the features the model **must learn** to solve it, rather than in the answer itself.

[![What is a pretext task: block diagram](assets/Pre_text_task.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F06-pretext-task-diagram.drawio)

**Example:** Each of the three auxiliary tasks below can generate its own targets:

![What is a pretext task: example](assets/06-pretext-task-example.png)

| Pretext task | Image transformation | What does the model predict? | Features to learn |
|---|---|---|---|
| Rotation [2] | Rotate a dog image | Rotation angle | The dog's posture and the positions of its head and legs |
| Jigsaw [4] | Cut a cat image into 9 pieces and shuffle them | Each piece's position | The cat's body parts and how they fit together |
| Colorization [5] | Remove the image's colors | Original colors | The objects in the image and their usual colors |

**What makes a good pretext task?**

- **Available targets:** the system can generate the answers without human annotation.
- **Requires understanding the content:** the learned features should help with the real task.
- **No shortcuts:** the model cannot solve it through tricks, such as artifacts left by image processing.

### 2. Image Pretext Task: Rotation Prediction
*Gidaris et al., ICLR 2018* [2]

**RotNet** learns by predicting the rotation of unlabeled images, using four angles: 0°, 90°, 180°, and 270°.

To predict the angle, the model needs to recognize objects, their parts, and their usual orientation. These features also support object recognition.

[![RotNet: block diagram](assets/rotnet-rotation-flow.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F07-rotation-prediction-diagram.drawio)

**Example:**

![RotNet: example](assets/07-rotation-prediction-example.png)

**Why multiples of 90°?** These rotations can be done by flipping the image without leaving artifacts the model could exploit. The paper also tested 2 and 8 angles, but 4 gave the best results.

**Results:** On CIFAR-10, which contains 10 object classes, including cats and dogs:

| Training method | Accuracy |
|---|---|
| Supervised (using all labels) | 92.80% |
| **RotNet (features learned without labels)** | **91.16%** |
| Random features (not learned) | 72.50% |

RotNet trails supervised learning by 1.64 percentage points, but outperforms it when each class has fewer than 1,000 labeled images.

**Limitation:** The rotation is hard to determine for images containing only round objects, such as a ball.

### 3. Video Pretext Task: Arrow of Time
*Wei et al., CVPR 2018* [3]

A still image does not show an animal's motion. This paper trains a model to distinguish a video playing forward from one played in reverse.

At the microscopic level, fundamental physical equations are time-reversible. Many real-world processes, however, cannot be reversed. The model needs to recognize motion patterns to determine the direction of time.

[![Arrow of Time: block diagram](assets/Arrow%20of%20Time.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F08-arrow-of-time-diagram.drawio)

**Example:**

![Arrow of Time: example](assets/08-arrow-of-time-example.png)

**Why clean the videos?** To prevent shortcuts. On UCF101, accuracy dropped from 98% to 90% after removing black borders. Part of the initial performance came from the borders rather than from motion.

**Results:** Action recognition on UCF101 (split 1):

| Initialization source | Accuracy |
|---|---|
| **Arrow of Time (without action labels)** | **86.3%** |
| ImageNet (using labeled images) | 85.7% |
| Random | 81.7% |

**Limitation:** Symmetric motion, such as a spinning wheel, looks the same in both directions and is hard to distinguish.

### **IV. Conclusion**
Learning approaches differ in how they use labeled and unlabeled data. Self-supervised learning uses unlabeled data through tasks with automatically available answers.

---

### **References**
[1] Z.-H. Zhou. *A Brief Introduction to Weakly Supervised Learning*. National Science Review, 2018.

[2] S. Gidaris, P. Singh, N. Komodakis. *Unsupervised Representation Learning by Predicting Image Rotations*. ICLR 2018. [arXiv:1803.07728](https://arxiv.org/abs/1803.07728)

[3] D. Wei, J. Lim, A. Zisserman, W. T. Freeman. *Learning and Using the Arrow of Time*. CVPR 2018. [Paper page](https://openaccess.thecvf.com/content_cvpr_2018/html/Wei_Learning_and_Using_CVPR_2018_paper.html)

[4] M. Noroozi, P. Favaro. *Unsupervised Learning of Visual Representations by Solving Jigsaw Puzzles*. ECCV 2016.

[5] R. Zhang, P. Isola, A. A. Efros. *Colorful Image Colorization*. ECCV 2016.

Cat and dog photos come from the [Open Images](https://storage.googleapis.com/openimages/web/index.html) dataset.
