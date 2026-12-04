# Week 2 - Foundation of Network Security

## 1. Activity 1- RSA Encryption and Socket Programming

The aim of the activity was to understand how symmetric and asymmetric encryption can be combined to security transmit a message that is confidential between a sender and receiver using Python sockets.

### A. Setting Up

The cryptography library was used for generating keys, encrypting and decrypting messages, while Python socket library was used for communication between the sender and the receiver

Installation command:

pip install cryptography

Three Jupyter Notebooks were created:

  - generate.ipynb
  - receiver.ipnyb
  - sender.ipynb

### B. Key Generation

The first step was to generate an RSA key pair using a key size of 2048 bits and public exponent of 65537.

The private key was generated first and then the public key was derived from it, both of the keys were saved locally in PEM format.

The public key is used by the sender to encrypt the AES key and the private key is used by the receiver to decrypt it.

Ouput:
✅ Keys saved: private_key.pem, public_key.pem

### C. Receiver (Server)

The receiver acts as a server that is listening to the incoming TCP connections on the localhost using port 65432.

The receiver performs the operations:

-  Loads the RSA private key
-  Establishes a socket and waits for the incoming connection
-  Receives the encrypted payload from the sender
-  Unpacks the encrypted AES ket, initialises vector and encrypted message
-  Decrypts the AES key using the RSA private ket with OAEP padding and SHA-256
-  Decrypts the original message using AES in CFB mode
-  Displays the decrypted message

### D. Sender (Client)

The sender acts as a client that connects to the receiver and sends an encrypted message.

The sender performs the operations:

- Loads the receiver's RSA public key.
- Generates a random 256 bit AES key and a 16 byte IV
- Encrypts the original message using AES in CFB mode
- Encrypts the AES ket using RSA public key with OAEP padding and SHA-256
- Packages the encrypted AES key, initialised vector and encrypted message using pickle
- Sends the encrypted payload to the receiver through a TCP socket

Output:
✅ Encrypted message sent!

### E. Execution and Results

The notebook should be executed in this order:

1. Run generate.ipynb to generate the RSA keys
2. Run receiver.ipynb to start the server
3. Run sender.ipynb in a separate notebook kernel while the receiver is waiting for a connection
4. Check the decrypted message displayed by the receiver

All three notebooks should use the same directory to access the generated keys

Receiver Output:
Waiting for connection...

Connected by ('127.0.0.1', 52204)

Decrypted message: Hello from the secure sender! This is confidential.

The decrypted messaged matches the original message defined in the sender notebook, showing that the encryption, transmission and the decryption were successful.

### F. Understanding the technologies used

 - RSA-2048, Asymmetric encryption used to protect the AES key
 - AES-256, Symmetric encryption used to encrypt the original message
 - OAEP, Padding mechanism used for RSA encryption
 - SHA-256, Hashing algorithm used within OAEP
 - CFB, Encryption mode used by AES
 - IV, Initialisation Vector used to introduce randomness into the encryption
 - Socket, Enables communication between the sender and the receiver
 - Pickle, Serialises and deserialises the transmitted payload
 - PEM, File format used to store cryptographic keys

### G. Security Limitation and Improvements

- The private key is stored without a password protection, to improve it, encrypt the private key and restrict acccess to it
- AES-CFB doesnt independently verify message integritym, to improve it, use authenticated encryption like AES-GCM
- The public key isnt authenticated, to improve it, verify the public key using digital certificates or another trusted mechanism
- Pickle is unsafe when deserialising untrusted network data, to improve it, use a safer serialisation format such as JSON, with input validation

### Reflection on Activity 1

This activity helped me understand more about the encryption, how symmetric and asymmetric can work together. RSA protects the AES keys and the AES provides a more efficient way of encrypting a message.

## 2. Peer Discussion and Feedback

During the activity, i had a chat with my friends Tobe and Kelvin about my career research and the jobs i had selected, after looking at them, they suggested that Databricks and Marshall Wace were the most suitable for me.

Databricks aligns with my interest in backend development and software engineering, and Marshall Wace get my interests of software engineering, investing and financial market into one.

The feedback i got was that i needed to improve on my collaboration skills and start preparing for techincal interviews. Even though i have some experience in developing university projects and personal projects, working with other people more would help me understand the professional aspect within the engineering teams.

I also have my friends some feedbacks, like how Tobe needed to improve on his understanding of algorithms and can improve on his problem solving and how Kelvin could get better at Java and also testing, those are some of the areas that i would like to progress as well. Kelvin has a great skill of being able to organise and deploy, which I could learn from.

To address the issues, I aim to focus on coding, practising them and also have been starting to create a new group project with some of my other friends, after that the next step is to prepare for technical interviews.



## References:
- Goldsmiths, University of London - Networks and Systems Security, Week 2 Workshop: Foundation of Network Security
- https://cryptography.io/en/latest/
- https://realpython.com/python-sockets/


