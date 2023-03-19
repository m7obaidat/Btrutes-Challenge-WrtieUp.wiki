Hi My name is Mohammad Obeidat, here you will find the Write-Up for Brutes Challenge in JIS CTF competition, that's held in 18-03-2023, this competition has 7 categories (OSINT, Misc, Cryptography,PWN,  Reverse Engineering, Digital Forensics, and Web)

Q1: what is the attacker ip?
Q2: what is the victim ip?
Q3:when did the attack started?(YYYY-MM-DD)
Q4: when did the attack started?(HH:MM:SS)
Q5: when did the attack ended? ( HH:MM:SS)
Q6:How Many Times the Attacker tried to bruteForce?
Q7: how many valid creditinals?
Flag Format : 
JISCTF{Q1_Q2_Q3_Q4_Q5_Q6_Q7}
Challenge Pcap File : 
https://www.mediafire.com/file/byxlixdwqtu1z83/Brutes.pcapng/file

**Q1+Q2**
Launching the Pcap File and Filtering http we can see that attacker ip is 10.0.2.15 and victim machine is 10.0.2.4
![01](https://user-images.githubusercontent.com/126258660/226156942-e60ad38c-c5b5-49ca-b80c-e445a8b87410.png)

**Q3+Q4**

The Start of Attack is when the attacker arrives to the website not the first BruteForce attempt so 2023-03-17 / 22:23:00 but The Description says that we need to convert it to Jordan time from GMT to GMT +3 So 2023-03-18 / 01:23:00 and we go to 18th of march cuz we passed 12:00 am so it’s a new day .
![02](https://user-images.githubusercontent.com/126258660/226157143-73ec92ca-ed43-4228-bbd2-e2767c942544.png)
![03](https://user-images.githubusercontent.com/126258660/226157183-d224cc0c-91aa-4a14-be84-68fe122a109d.png)

**Q5 **
The end we filter http and login again and we see last packet and its 
22:24:14 and also need to convert to Jordan time so 01:24:14 
**Q6**
Here I struggled because I filtered post request and they were 1854 
post request so I thought 1854 tries but no when I filtered login.php 
and has hydra I found out that 3 packets were normal tries and not 
brute forces so 1851 brute force tries
(http.request.method == POST)
![04](https://user-images.githubusercontent.com/126258660/226157364-ac536604-5747-4faa-beb1-dade6eac5ac5.png)
![05](https://user-images.githubusercontent.com/126258660/226157410-e415dc4a-2c06-45dc-bce9-26a7502be7dd.png)
http.user_agent == "Mozilla/5.0 (Hydra)" && http.request.method == POST 
![06](https://user-images.githubusercontent.com/126258660/226157488-2a97e253-d599-4a6e-b5b0-871ac6538454.png)

**Q7:**
So finally last question I got help from (https://apackets.com/upload) A-Packets WebSite  so when I uploaded the pcap file it told me that were **0** credtinals found
![07](https://user-images.githubusercontent.com/126258660/226166103-24be6e58-703a-48b8-8ded-075990501958.png)

So after get the quastions answers we got this : 

**Attacker = 10.0.2.15**

**Victtam = 10.0.2.4**

**date = 17-03-2023 ----> GMT +3 18-03-2023**

**Start Time  = 22:23:00 GMT --- > GMT +3  = 01:23:00 Jordan Standard Time**

**End Time = 22:24:15 GMT --->GMT +3 01:24:14 Jordan Standard Time**

**brute = 1851**

**Valid Creds = 0** 

=======================

**Flag in GMT time :**

**JISCTF{10.0.2.15_10.0.2.4_17-03-2023_22:23:00_22:24:15_1851_0}**


**Flag After Converting to GMT +3 Jordan Standerd Time :**

**JISCTF{10.0.2.15_10.0.2.4_18-03-2023_01:23:00_01:24:14_1851_0}**


