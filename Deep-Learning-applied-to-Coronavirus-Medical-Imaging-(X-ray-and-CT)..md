
***

_**English version:**_

***


***

GENERAL PROJECT DATA:

***


REDCHECK INTERMEDIACAO E TECNOLOGIA LTDA, a private legal entity, registered with CNPJ / MF under nº 33.448.874 / 0001-65, headquartered at Rua Oscar Freire, nº 2040, CEP 05409-011 - SP - Brazil, operates with Telemedicine and Artificial Intelligence applied to medical images.
In the face of the crisis caused by the Coronavirus-related pandemic, we decided to establish an OpenSource and Collaborative project (non-profit) aiming to create artificial intelligence to support medical decision-making in CT scans of the chest and chest radiography, for this we established a partnership with Delta Hub, as well as support from several institutions whose logos are on the project page:

https://covid.redcheck.com.br

To concretize the creation of these tools, we ask for the collaboration of all doctors and clinics that can send images related to suspected, confirmed, or discarded coronavirus cases through the platform.
The images are the property of those who send them, is anonymized, and kept for access only by them, preventing the principles governing the safeguarding of patient data from being violated, as is already RedCheck's practice.
RedCheck uses a platform with end-to-end encryption, and multiple backup systems for the security of the data sent. All registered users have a confirmed identity, as well as patients.



***

COLLABORATION MODEL:

***


Doctors and Clinics - All duly accredited doctors and clinics can participate by sending images on the platform and using the predictions made by Artificial Intelligence, without any present or future cost.
Patients - As the system has an embedded system for sending reports by e-mail or through Token, they can use the platform to monitor the descriptions of their exams, if necessary, without any present or future cost.
Scientists and Artificial Intelligence and Computer Vision Groups - Due to the sensitive characteristics and principles that govern the safeguarding of patient data, we will not be able to make the database available to the public, however, suggested models can be sent for training in the dataset, being the results obtained promptly published on this page and sent to the group, along with performance ranking.
Scientists and Evidence-Based Medicine Groups - The tools are open for doctors to send their exams and check the Artificial Intelligence (AI) classification performance, in addition, the AI model itself will be made available on this page so that it can be implemented and tested on other platforms. It is of fundamental importance to the external validation of the results by research groups; we are available for any clarifications.


***

THE CURRENT MODEL OF ARTIFICIAL INTELLIGENCE:

***


VGG16 + CAM. The proposed model consists of the convolution layers of a VGG16 trained for the imagenet data set.
 
For training the network with a small amount of data, we freeze the first four convolution + pooling blocks and retrain only the last layer:

 

In the output of the last convolution block, we apply Global Pooling, which facilitates the interpretation of information learned by networks and reduces the need for regularization. In contrast to traditional architectures, we have a simpler model, interpretable, and with a lower computational cost. Together with the features already learned by VGG16 we have a robust and interpretable model.
 
After applying Global Average Pooling, we pass the output to a Softmax function and generate the classification result.

 

The great advantage of this architecture is the possibility of generating the CAM (Classification Activation Map) that makes visible the information learned by the model. This helps us to eliminate the "Black Box" problem and allows us, in addition to performing the classification, to show us the regions of the images that were relevant to the network's decision making. This network, when well trained, can be an appropriate tool mainly for functions that involve analysis of visual patterns in images.

General parameters of the model:
Below are the metrics used to train this model.
Learning rate: 0.01
Activation: Softmax
Optimizer: SGD
Input_shape: (170,256.3)
Output_shape: 2
Classes: Normal and Suspected Coronavirus
Loss function: binary_crossentropy.

Training information:
Awaiting data generation.

Model performance information:
Awaiting data generation.

Other considerations:
The model above is an initial proposal to develop a solution that helps healthcare professionals to detect patterns in imaging tests for Coronavirus infection quickly and easily. We are available to include new implementations and ideas to improve the model's performance.

***

Contact details:

***

julio.c.p.rocha@gmail.com ML RedCheck engineer.
OR
redcheck@redcheck.com.br
