Welcome to the CSN-150-Midterm wiki!

Project name: Sending Messages Through WhatsApp

Purpose: Using a ESP32 to send myself messages to WhatsApp

Equipment: 
1. ESP32CAM
2. USB Micro Data Cable

Link to documentation followed:
https://randomnerdtutorials.com/esp32-send-messages-whatsapp/

Steps I followed:
1. I went into my WhatsApp app and added this number to my contact list: +34 621 331 709
2. I sent the following message to the number to receive an API key: "I allow callmebot to send me messages"
3. I received the API key and went to this website replacing anything inside [ ] with my information I got from the bot and a custom message saying "Hi"  to send myself via message on WhatsApp and test to see if it works: https://api.callmebot.com/whatsapp.php?phone=[phone_number]&text=[message]&apikey=[your_apikey]
4. After testing and was successful, I went into my Arduino and went to Sketch > Include Library > Manage Libraries to search for URLEncode library by Masayuki Sugahara and process to download the sketch
5. I created a new sketch with the newly URLEncode and copy and paste an example code that was given by Masayuki on the site and edited by putting for example my ssid for my hotspot
