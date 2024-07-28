                                    Day 9 :Password cracking
Step1:open the terminal go to the terminal type command (sudo su).
![Screenshot 2024-07-28 110450](https://github.com/user-attachments/assets/94ef6ac1-2cd5-43fa-a328-56223b967511)
Step2:Next create the text file.
![Screenshot 2024-07-28 110525](https://github.com/user-attachments/assets/bc7c810c-d4d4-4e26-aed6-c9aabba3fd44)
![Screenshot 2024-07-28 110651](https://github.com/user-attachments/assets/c91dbc7c-01ae-4002-a323-77f3ba1b8dd5)
Step3:After text file convert into zip file.
![Screenshot 2024-07-28 111031](https://github.com/user-attachments/assets/92fd608d-e2ce-4ca0-b26d-f9321c1537f0)
![Screenshot 2024-07-28 111052](https://github.com/user-attachments/assets/001a44f0-3e94-48b3-be97-ee7cbd4d5b42)
Step4:Go to the terminal open desktop enter the command man john.
![Screenshot 2024-07-28 110832](https://github.com/user-attachments/assets/76a23df7-ad89-49b1-8f10-ef07f8a19e89)
Step5:Enter the command zip2john sha.zip>hash.txt
![Screenshot 2024-07-28 111325](https://github.com/user-attachments/assets/b08cf10f-34cb-437f-bb13-bc9787b6c378)
Step6:Next use  the command john --format=zip hash.txt
Step7:Finally get the result will be displayed 
![Screenshot 2024-07-28 111614](https://github.com/user-attachments/assets/db7d8427-ba54-482f-8516-eb2e5c488e70)
  