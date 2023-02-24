Hi My name is Mohammad Obeidat, here you will find the Write Up for Transmission Challenge in 
JUST CTF v4 competition, that's held in Jordan University of Science and Technology, this competition has 7 categories 
(OSINT, Machines, Misc, Cryptography, Reverse Engineering, Digital Forensics, and Web) 

now let's go to write the solution of Transmission Challenge, in these screenshot, we notice Bluetooth transmission data, so we filter L2CAP protocol to pickup data so write **btl2cap** 
![My Write Up 01](https://user-images.githubusercontent.com/126258660/221191782-efaebda5-1540-43fe-9e91-66e96ac57459.png)
![My Write Up 02 ](https://user-images.githubusercontent.com/126258660/221193171-6f27266f-7b84-4c3e-b22b-31fb4dc4b082.png)

![Write up 04](https://user-images.githubusercontent.com/126258660/221193472-584575c6-42cf-44fa-

![07](https://user-images.githubusercontent.com/126258660/221205087-8dcca58c-79bc-4bdc-b70f-a

![08](https://user-images.githubusercontent.com/126258660/221205159-8aefa497-02e1-4875-a0e3-af8d140df763.png)
7e31b50c51b.png)

In packets number 43,44,45 we found Bluetooth transmission with SDU L2CAP Protocol in 3 packets, **Copy ** the packets as HEX stream to each 
packet delete the first 10 (Length, CID, Control) bytes and last 4 bytes(FCS)
