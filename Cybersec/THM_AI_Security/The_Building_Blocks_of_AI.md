[room link](https://tryhackme.com/room/aimlsecuritythreats)
  
THM has agents, on which we can test our AI exploitation skills.

### Artifical Intelligence (AI)
 - the field dates back to 1950s
 - machines that "simulate human intelligence"
  
### Machine Learning (ML)
 - subset of AI, made AI popular again
 - machines that "learn" from data and improve over time without being explicitly programmed
 - `overfitting` = model is so familiar with training data that it fails to generalize to new data

### ML Algotithms

`supervised learning` = model is trained on labeled data (input-output pairs)  
(eg. spam detection, image classification)

`unsupervised learning` = model is trained on unlabeled data,finds patterns and relationships  
(eg. detecting anomalies, behavioral clustering)

`semi-supervised learning` = model is trained on a small amount of labeled data and a large amount of unlabeled data  
(eg. fraud detection, other systems where labeling is expensive)

`reinforcement learning` = model learns by interacting with environment, receives feedback in form of rewards or penalties  
(eg. game playing, autonomous systems)

### Neural networks & Deep Learning
`neural networks` = layers of interconnected nodes (neurons)
 - simulating a human brain
 - **input layer** - receives raw data
 - **hidden layers** - process data and extract complex features
 - **output layer** - produces final predictions or classifications

each node represents a neuron and each connection between nodes acts as a synapse. Each connection has a weight, determining its influence on the next layer. These weights are adjusted during training to best fit the data.

`deep learning` = deep neural networks with many layers (>= 3)
 - complex patterns and representations
 - does not need training examples, just a lot of data (which Internet provides)

### LLMs

`large language models` = deep learning models trained on massive text data
 - capable of understanding and generating human-like text
 - works similarly to neural networks, just on a larger scale
 - **backpropagation** is used to adjust model parameters
 - pre-trained on diverse datasets, using **transformer** neural networks
 - fine-tuned for specific tasks with reinforcement learning from human feedback (`RLHF`)
 - chatbots, agents, ...


### Example

imagine a neural network that recognizes handwritten digits:

early layers detect simple features like edges and curves. Deeper layers combine these features to recognize more complex patterns, such as the shape of a digit.

A straight vertical line increases the likelihood of a 1 or 7  
Curves push probability toward 3, 8, or 0.  

The final output layer has 1 node per digit (0-9), and the node with the highest activation indicates the predicted digit.


