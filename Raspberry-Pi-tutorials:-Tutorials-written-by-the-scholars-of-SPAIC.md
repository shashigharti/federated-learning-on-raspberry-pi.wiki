### Tutorials
* **Connecting Raspberry Pi to the Internet** - [Suparna S Nair](https://github.com/suparnasnair)
* **First Steps with your Raspberry Pi** - [Suparna S Nair](https://github.com/suparnasnair)
* **Federated Learning of a Recurrent Neural Network for text classification, with Raspberry Pis working as remote workers** - [Muhammad Naufil](https://github.com/mnauf)
* **Getting started with Raspberry Pi — Install Raspian on your Raspberry Pi using Windows** - [Helena Barmer](https://github.com/helenabarmer)
* **Setup guide - What parts are needed for federated learning on Raspberry Pi?** - [Elena Kutanov](https://github.com/EVikVik)
* **Project Equipment Setup** - [Joyce Chidiadi](https://github.com/Joycechidi)

***

## Connecting Raspberry Pi to the Internet
**Author:** Suparna S Nair (@Suparna S Nair)
- **Medium article:** Read [here](https://medium.com/@suparnasnair/connecting-raspberry-pi-to-the-internet-7a6e98da21ac)

***

## First Steps with your Raspberry Pi
**Author:** Suparna S Nair (@Suparna S Nair)
- **Medium article:** Read [here](https://medium.com/@suparnasnair/first-steps-with-your-raspberry-pi-5917f980a48)

***

## Federated Learning of a Recurrent Neural Network for text classification, with Raspberry Pis working as remote workers
**Author:** Muhammad Naufil (@Muhammad Naufil)
- **Medium article:** Read [here](https://medium.com/@m.naufil1/federated-learning-of-a-recurrent-neural-network-for-text-classification-with-raspberry-pis-6ce184f85a2a)

***


## Getting started with Raspberry Pi — Install Raspian on your Raspberry Pi using Windows
**Author:** Helena Barmer (@Helena Barmer)
- **Medium article:** Read [here](https://medium.com/@sarahhelena.barmer/getting-started-with-raspberry-pi-install-raspian-on-your-raspberry-pi-using-windows-e6df42decf56)


***

## Setup guide - What parts are needed for federated learning on Raspberry Pi?
**Author:** Elena Kutanov (@Elena Kutanov)
- **Medium article**: Read [here](https://medium.com/@elena.kutanov/setup-guide-what-parts-are-needed-for-federated-learning-on-raspberry-pi-7c0c7b06ab3b)
- **Download PDF:** Click
[here](https://github.com/shashigharti/federated-learning-on-raspberry-pi/files/3509012/Setup.guide.pdf) to download

***
## Project Equipment Setup
**Author:** Joyce Chidiadi (@Joyce) 

This project requires the following equipment:
### Raspberry PIs
- -- > 2 Raspberry PIs 3 B+ running Raspbian Stretch 4.14
- -- > The PIs are connected to the internet via Ethernet cables.
- -- > Each PI has its own static IP(Internet Protocol) address.
### Laptop or Desktop
- -- > The laptop or desktop machine is running Ubuntu 18.04 LTS and connected to the same LAN where the Raspberry PIs through a switch.
### Ethernet Port
A TP-Link 5-Port Ethernet Switch was used
### Libraries and Dependencies
The following are the major python libraries and dependencies used in the project
1. Install Python 3.6.7 which is the version that seems to be compatible and more stable with PySyft and PyTorch at the moment.
2. Install PyTorch 1.0.0
This section proves difficult and took several hours to complete. Some of the project members had the experience where their installation got stuck or even crashed halfway through. Before installing PyTorch a swap file was created. Then install PyTorch.
3. Install PySyft and its dependencies