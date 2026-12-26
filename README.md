# Vision Shield

A surveillance project with a desktop app and a mobile app. It covers intrusion alerts, vehicle counting and ID-card entry at a gate.

This repository has the project overview and screenshots. The source code is not included.

![Desktop app comparing a video with a marked zone used for intrusion alerts](vsntp2.png)

## What it does

- **Intrusion alerts:** mark a zone in the video and get an alert when a person enters it.
- **Vehicle monitoring:** count vehicles in and out, and flag vehicles that stay too long.
- **Number plates:** keep number plate data in the desktop app.
- **Gate entry:** scan a CNIC (Pakistan's national identity card) and upload the visitor's details from a phone.
- **Mobile app:** see vehicle counts away from the desk.

## Built with

| Part | Technology |
| --- | --- |
| Mobile and desktop apps | Flutter |
| Backend | Python |
| Computer vision | YOLOv8, OpenCV |
| Data | Firebase Realtime Database |

## More screenshots

| Vehicle counts on mobile | Gate entry on mobile |
| --- | --- |
| <img src="vsntp4.png" width="260" alt="Phone showing total cars, cars in and cars out"> | <img src="vsntp5.png" width="260" alt="Gate data entry form with a Scan CNIC button"> |

![Desktop app registration screen](vsntp3.png)
