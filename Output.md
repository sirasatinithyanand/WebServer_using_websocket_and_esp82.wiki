# Welcome to the WebServer_using_websocket_and_esp82 wiki!


After uploading the code into the esp82:
open the serial monitor and wait for the esp82 to provide you with an IP address.
connect other devices to the same network or hotspot as esp82.
enter the IP address in the devices connected to the same network
you will get access to the website which triggers the led on the esp82
make sure you start capturing packets in Wireshark before uploading the code 
analyze the packets

<img width="960" alt="on" src="https://user-images.githubusercontent.com/77708480/204071409-5c4250f7-3ae4-486a-9e16-f57366dcdd11.png">

the image given above is the webpage used to trigger the LED on the esp82

initial handshake:

<img width="642" alt="handshkae" src="https://user-images.githubusercontent.com/77708480/204074039-9d432ddb-6989-4931-89ab-6af9dfcf62c2.png">

WebSocket message analysis:

<img width="641" alt="websocket_message_analysis" src="https://user-images.githubusercontent.com/77708480/204074081-24625773-2c2e-447b-a446-c56ad5a18660.png">

Toggle request to turn on LED:

<img width="643" alt="toggle_request_on" src="https://user-images.githubusercontent.com/77708480/204074140-474802a5-7d1c-4a5e-83c2-8d4c7149f69b.png">

Server Response:

<img width="642" alt="server_response" src="https://user-images.githubusercontent.com/77708480/204074174-dbcf052d-a624-4d06-8e14-ab97c22b3812.png">

LED State and Website update:

<img width="139" alt="led_on" src="https://user-images.githubusercontent.com/77708480/204074189-94088d96-6fa8-4434-a9f9-14657668ddc5.png">
<img width="385" alt="website_on" src="https://user-images.githubusercontent.com/77708480/204074192-737d9d33-7cde-496b-8d74-dfb80a704edd.png">

Toggle request to turn off LED:

<img width="644" alt="image" src="https://user-images.githubusercontent.com/77708480/204074246-2917583d-f361-4522-b1c1-ab7a6567d581.png">

Server Response:

<img width="644" alt="image" src="https://user-images.githubusercontent.com/77708480/204074302-2c78a6ef-fbd5-4801-a8eb-15600bdc76a8.png">

LED state and Website update:

<img width="116" alt="image" src="https://user-images.githubusercontent.com/77708480/204074335-ac1063df-48bc-408a-9cab-2b2907a3f9e9.png">
<img width="319" alt="image" src="https://user-images.githubusercontent.com/77708480/204074342-43a624cb-e292-4dc4-8fe1-5d13756261a7.png">


