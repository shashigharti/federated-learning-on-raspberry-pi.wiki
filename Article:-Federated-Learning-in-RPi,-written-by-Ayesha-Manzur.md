# Federated Learning On Raspberry Pi

## Federated learning
First proposed by Google, federated learning is described as an alternative to centralized artificial intelligence (AI) training where a shared universal model is trained under the coordination of a central server, from a combination of participating devices. The various devices in this model can add to the model’s training and knowledge and simultaneously keep most of the data in the device. Figure 1 below shows a general outline of how federated learning works.
The approach to federated learning is described by Google in four straightforward bullet points:
* A subgroup of existing clients is chosen, each downloading the present model.
* Based on their local data, each client in the subgroup computes an updated model.
* The central server receives the model updates from the chosen clients.
* The models are then aggregated by the server to develop an updated global model.

![](https://images.app.goo.gl/N3CkZ8Ht2EdoMTG76)

Figure 1: A general representation of how federated learning works. A. An individual’s mobile personalizes the model locally, based on the user’s usage. B. Several user's updates are aggregated (usually by averaging). C. A consensus change to the shared model is constructed and the process is repeated. (Image is taken from Google AI Blog: Federated Learning: Collaborative Machine Learning without Centralized Training Data)

## Raspberry Pi
A Raspberry Pi (RPi) is a low-cost basic computer originally aimed at educating students in computing and making computing education more accessible. Today, RPis are globally used to learn programming languages, build hardware projects, perform home automation and even used in industrial applications.
The RPi runs Linux and carries a set of general purposed input/ output (GPIO) pins that enable us to control electronic components for physical computing and explore the Internet of Things (IoT). As shown in Figure 2 below, the RPi is contained on a single circuit board that features ports for HDMI, USB, Ethernet, Composite Video, Audio, Power, Internet and SD Card.

 ![](https://images.app.goo.gl/15kHaw29VKzVw8gdA)
Figure 2: A Raspberry Pi with all its components labeled. (Image is taken from "Getting Started with the Raspberry Pi" from codeclub.com)

## Project
This project aims to use federated learning to assemble a model in the RPi which allows the model to be personalized and trained locally and removes the need to send the data to the central server.
The first part of the project involves setting up PySyft, a privacy-protecting framework for federated learning, on an RPi.
The second part involves training a recurrent neural network (RNN) on RPis for text classification through federated learning. In other words, our neural network will be trained to classify an individual’s surname to its most likely language of origin.
Federated learning can process several batches of data from a cluster of RPis without sharing any data between the RPis and the central server. A study conducted in 2018 involved arranging a set of six RPis to communicate with each other and collaboratively train a neural network to recognize the Fashion Mnist data set. Performance tests with RPis gave results that show that federated averaging outperforms single-node training due to 100x reduction in bandwidth requirement and 4x decrease in training time (compared to distributed training). This is because a single RPi is deficient in the processing power to effectively process the entire data-set. Through distributing the data-set over six RPis the workload is decreased for each RPi and the training is sped up. 
Hence, federated learning helps bring about smarter models, lower latency and lower power usage altogether while maintaining privacy. Another immediate advantage of federated learning is that along with updating the shared model, the improved model sent back to the mobile is ready to use immediately, powering experiences based on the individual's usage.

## Resources
https://blog.openmined.org/federated-learning-of-a-rnn-on-raspberry-pis/

https://ai.googleblog.com/2017/04/federated-learning-collaborative.html

https://codeclubprojects.org/en-GB/raspberry-pi/getting-started/

https://mc.ai/raspberry-pis-federated-learning/

https://towardsdatascience.com/the-new-dawn-of-ai-federated-learning-8ccd9ed7fc3a

https://hackernoon.com/a-beginners-guide-to-federated-learning-b29e29ba65cf

https://www.google.com/amp/s/blog.openmined.org/federated-learning-of-a-rnn-on-raspberry-pis/amp/

https://opensource.com/resources/raspberry-pi

https://www.google.com/amp/s/www.techrepublic.com/google-amp/article/raspberry-pi-the-smart-persons-guide/

