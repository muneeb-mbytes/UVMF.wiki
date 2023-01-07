# Leaf Sequence: 

* It is the main VIP sequence provided by the vendors. 
* we use sequence layering in order to start the leaf sequence from our test case.
* Sequence layering means using virtual sequences pointing to null in order to start the leaf sequence without disturbing the vendors VIP.

![Untitled Diagram-Page-1 drawio (1)](https://user-images.githubusercontent.com/113415528/211134503-8d4197b8-ee5c-4758-8126-2e0980b0f1c5.png)

  
                          Fig: Leaf sequence  

* Here leaf sequence is the vendor sequence and parent, grandparent sequence is our own sequences which are virtual sequences.  
* The leaf sequence is instantiating inside the our sequences.  
* Inorder to start the leaf sequence first we start the grandparent sequence using start method by passing null as the sequencer. Then body task of grandparent contains parent sequence start method with the sequencer has null and will execute the body task of grandparent which will point to the parent sequence body task.
* Then parent body task contains the leaf sequence start method which has real sequencer and starts the sequence of leaf sequence.