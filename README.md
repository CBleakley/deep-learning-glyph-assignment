![Python](https://img.shields.io/badge/Python-3.x-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Neural Nets](https://img.shields.io/badge/Models-CNN%20%7C%20RNN%20%7C%20Transformer-brightgreen)


# Background

This repository contains the training scripts and final submission for the *Foundations of Deep Learning* module at University College Dublin taught by Prof. Guénolé Silvestre.

## Assignment description

The assignment consisted of three tasks, each based a labelled dataset provided by Prof. Silvestre. The datasets contain time-series stroke coordinates captured while subjects were aurally prompted to draw single characters or sequences of characters.

### Task 1: Glyph Classification CNN

- Design and train a convolutional neural network (CNN) to classify glyphs.
- Test accuracy: **94.74%**
- Dataset size: **80k**

### Task 2: Seq2Seq RNN

- Design and train a sequence-to-sequence recurrent neural network (RNN) to predict token sequences from stroke sequences.
- Test Levenshtein accuracy: **90.58%**
- Dataset size: **88k**

### Task 3: Seq2Seq Transformer

- Design and train a transformer to predict token sequences from stroke sequences. The input stroke sequence is a full math equation, the output token sequence is the same math equation but in postfix notation, leveraging the transformer's attention mechanism.
- Test Levenshtein accuracy: **76.35%**
- Dataset size: **208k**

