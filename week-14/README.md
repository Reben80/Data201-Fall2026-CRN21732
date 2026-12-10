# Week 14 — Dec 10: Deep Learning for Images

**DATA 201: Statistical Methods in Data Science**

**Instructor:** Rebin Muhammad, Montgomery College

How can a computer recognize a handwritten digit it has never seen before? This week connects our neural-network lesson to convolutional neural networks (CNNs).

## What you should be able to explain

- An image is a grid of numeric pixel values.
- A CNN reuses learned filter weights at different image positions.
- A feature map records a filter's responses; max pooling makes maps smaller.
- Training, validation, and test data have different jobs.
- A strong accuracy score can still hide individual mistakes.

## Lecture and live demos

- [Lecture slides — PDF](Week14_Deep_Learning_Slides.pdf)
- [Download the Slides.com import ZIP](slides_deck-week14.zip)
- [Offline HTML deck and speaker notes](slides-upload/): download the folder and open `index.html`. Keep its asset and `lib` folders beside it.
- [Quick, Draw! data gallery](https://quickdraw.withgoogle.com/data): compare drawings in one category. What varies, and what stays recognizable?
- [TensorFlow Playground — no hidden layer](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&networkShape=&seed=0.54712&showTestData=true&discretize=true&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)
- [TensorFlow Playground — two hidden layers, 8 + 2 units](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&networkShape=8,2&seed=0.54712&showTestData=true&discretize=true&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)

Predict before pressing Play. The Playground links use the same circle-classification task and input features; only the network architecture changes. This is a dense-network demonstration, separate from our CNN lab. One hidden layer can also model a curved boundary; the demo does not establish that deeper is always better.

## Open the guided CNN lab

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Reben80/Data201-Fall2026-CRN21732/blob/main/week-14/Week14_CNN_Guided_Lab.ipynb)

[View or download the notebook](Week14_CNN_Guided_Lab.ipynb).

1. Save your own copy in Google Drive and run the notebook in order. Use a T4 GPU if available; CPU training may take longer.
2. Run the provided training helper. You do not need to write it from scratch.
3. Write both predictions, the dense-model observation, and the **four core answers** in the answer cells.
4. Compare the dense network and the CNN on the same held-out test images, then inspect feature maps and mistakes.

Parameter counting is an **optional extension** at the end. Outputs start empty so you can save your own results. Exact scores may vary. This notebook mounts Google Drive to cache MNIST; it does not require a separate dataset CSV.

## Reading and final-project preparation

- [ISLP Chapter 10](../week-12/ISLP-Ch10.pdf)
- [Final project: requirements, model choices, and rubric](../final-project/)
- [Week 15: presentation and submission checklist](../week-15/)

The final project uses **tabular data** and allows a neural network, decision tree, or random forest. The CNN lab is practice with image models; a CNN is not required for the final project.

Check Blackboard and Microsoft Teams for the lab submission location and any additional class announcements.

---

[Full course schedule](../README.md)
