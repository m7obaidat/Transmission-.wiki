Hi My name is Mohammad Obeidat , here you will find the WriteUp for Transmission Challenge  in 
JUST CTF v4 competetion , thats held in Jordan University of Science and Technology , this competetion has 7 categories 
( OSINT , Machiens , Misc , Cryptography , Reverse Engineering , Digital Forensics , and Web ) 

now lets go to write the solution of Transmission Challenge , 
![My WriteUp 01](https://user-images.githubusercontent.com/126258660/221191782-efaebda5-1540-43fe-9e91-66e96ac57459.png)
in this screenshot we notice Bluetooth transmission data so we filter L2CAP protocol to pickup data so write **btl2cap** 
![My WriteUp 02 ](https://user-images.githubusercontent.com/126258660/221193171-6f27266f-7b84-4c3e-b22b-31fb4dc4b082.png)
![Writeup 04](https://user-images.githubusercontent.com/126258660/221193472-584575c6-42cf-44fa-82b9-5a1c548af6a9.png)
in packets number 43,44,45 we found Bluetooth transmission with SDU L2CAP Protocol in 3 packets 
