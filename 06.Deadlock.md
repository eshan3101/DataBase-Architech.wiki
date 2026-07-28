**What is a Deadlock?**

A deadlock happens when:

Session 1 locks Row A and waits for Row B.
Session 2 locks Row B and waits for Row A.

Now neither session can continue.

Oracle detects this automatically and throws:

**  ORA-00060: deadlock detected while waiting for resource **

TERMINAL 1
<img width="358" height="149" alt="image" src="https://github.com/user-attachments/assets/3fcecbb2-096b-43f3-9fa1-33606320dc00" />

<img width="365" height="182" alt="image" src="https://github.com/user-attachments/assets/a5a957ec-e7d1-4486-9a31-2bc883f5166e" />

<img width="455" height="259" alt="image" src="https://github.com/user-attachments/assets/f31a9d45-4723-4a21-915c-8ac524ddebb1" />

<img width="515" height="103" alt="image" src="https://github.com/user-attachments/assets/2d597de6-f41c-4df6-be74-4ac3ba2ac579" />

<img width="461" height="99" alt="image" src="https://github.com/user-attachments/assets/df943f4e-490a-4402-88f8-469a31f9de40" />

<img width="372" height="112" alt="image" src="https://github.com/user-attachments/assets/11918119-c7c2-4602-81b7-e222b0e18348" />

<img width="448" height="97" alt="image" src="https://github.com/user-attachments/assets/989ce82f-74a8-4bea-9884-5f1124958b71" />

<img width="326" height="125" alt="image" src="https://github.com/user-attachments/assets/613e8534-dbf4-4165-9907-13c1bd087ea6" />



TERMINAL 2

<img width="279" height="104" alt="image" src="https://github.com/user-attachments/assets/61ca455a-9e6a-4a8f-82dd-95cb66a4326a" />

<img width="379" height="215" alt="image" src="https://github.com/user-attachments/assets/fe02f268-c01e-452a-8537-1acf4a385c97" />

<img width="305" height="109" alt="image" src="https://github.com/user-attachments/assets/c6f74962-8a17-430c-8335-72409854b32d" />

terminal 1 got hanged
<img width="544" height="224" alt="image" src="https://github.com/user-attachments/assets/0f597d7a-f57a-49d2-81df-486ff68f710f" />

terminal 2 got hanged
<img width="257" height="80" alt="image" src="https://github.com/user-attachments/assets/eb1b0baa-bee2-4e8f-af45-11f0d61f70a3" />

ROLLBACK
<img width="299" height="116" alt="image" src="https://github.com/user-attachments/assets/771b9706-b439-4d2d-8d75-60fb20834ca9" />

TERMINAL 2
<img width="201" height="102" alt="image" src="https://github.com/user-attachments/assets/f35f5246-80ba-458d-ad42-c8e9d3d2279c" />




