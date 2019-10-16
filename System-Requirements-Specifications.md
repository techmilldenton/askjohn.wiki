# System Requirements Specifications

## 1. Project Summary

The kiosk project was inspired by a kiosk that is set up in downtown Dallas. Most communities don&#39;t have the money to set up such a kiosk but could benefit greatly through its utility for community awareness, tourism, and community feedback.

This project is meant to develop an open-source kiosk framework that can be applied by any organization and with minimal hardware requirements.

## 2. Points of Contact

Drew Ballard

Phone: 903.941.0117

Email: [ChristianBallard@my.unt.edu](mailto:ChristianBallard@my.unt.edu)

Kendal Huckabee | Team Scribe

Phone: 903.721.2228

Email: [KendalHuckabee@my.unt.edu](mailto:KendalHuckabee@my.unt.edu)

Jon Mays

Phone: 505.280.8804

Email: [JonathanMays@my.unt.edu](mailto:JonathanMays@my.unt.edu)

Matthew McKelvain | Project Manager

Phone: 817.832.6966

Email: [MatthewMcKelvain@my.unt.edu](mailto:MatthewMcKelvain@my.unt.edu)

## 3. Introduction

This document describes the system requirements for the TechMill Denton Kiosk project. System requirements explain what functions and features can be expected from the final product. The document will also cover project constraints and external interfaces.



## 4. Overall Description

### 4.1 Functions

- Information about user interests can be gathered through surveys taken through the kiosk
- The program will track how the system is being used
- The kiosk software will display local information such as weather, air quality index, nearby businesses, map, news, and events.

### 4.2 Use Cases

- Non-local
  - Non-locals are any visitors coming from outside the city.
  - Visitors to the city can easily get access to information about businesses and events nearby.
- Local
  - Locals are residents of the city.
  - Locals can easily find information about upcoming events and public transit information.
- Admin
  - Admins are those who are responsible for configuring and maintaining the system.
  - Access to a control panel that can change what information is visible to the public, or recover surveys stored locally on the device.

### 4.3 Operating Environment

The system will be operating on the Raspbian Operating System on a Raspberry Pi computer. The Raspberry PI will be attached to a TV which is inside a protective enclosure. The assembly can be used both indoors and out and year round operation.

### 4.4 User Documentation

- Basic use tool tips for Local/Non-Local user
- Configuration setup manual for Admin users

### 4.5 Assumptions and Dependencies

- Assume that there will always be a network connection.
- The system hardware will always be powered on.

### 4.6 Project Constraints

- The system will be running on a Raspberry Pi and should not be resource intensive.
- The system will need to handle users survey information which may include personal contact information.
- The project will have a limited budget reserved for testing equipment.



## 5. External Interfaces

### 5.1 User Interface

- Help icon on every screen that explains basic use information
- Home icon on every screen to return to the home screen that shows all user available options
- An easy to read font will be used throughout the entire system
- The system will use background and text colors that are complimentary and easy to read text when overlaid
- The system shall avoid being placed in direct sunlight as this could affect the user&#39;s ability to see information on the screen

### 5.2 Hardware Interface

- Air quality monitor sensor
- Touchscreen overlay
- Video output to a television display

### 5.3 Software Interface

- The kiosk system shall communicate with DCTA (Denton County Transportation Authority) to provide transit information
- The kiosk system shall communicate with the National Weather Service to provide weather information
- The kiosk system shall communicate with City of Denton to provide local event information
- The kiosk system shall communicate with TechMill&#39;s air quality index site to provide air quality information
- The kiosk system shall use Raspbian as the operating system
- The kiosk system shall run from a web browser

### 5.4 Communications

- HTTP/S network communication to update weather from a weather service
- HTTP/S network communication to update public transit times from DCTA/Trasitime API
- HTTP/s network communication to pull local event information from City of Denton&#39;s online calendar API
- HTTP/S network communication to put survey results into an offsite database (REST)
- HTTP/S network communication for Google Maps API
- NTP communication with a NIST time server

## 6. System Features

### 6.1 Functional Requirements

| R01 | The program shall run locally so that it does not require downloading pages from remote web server |
| R02 | The program shall display the air quality index |
| R03 | The program shall display public transit information |
| R04 | The program shall display current weather information |
| R05 | The program shall display local time |
| R06 | The program shall run on Raspbian Linux on a Raspberry Pi |
| R07 | The program shall collect user surveys |
| R08 | The program shall store survey data on remote database |
| R09 | The program shall show local news and events |
| R10 | The program shall operate with an on-screen keyboard |
| R11 | The program shall display a local map |
| R12 | The program shall aggregate usage analytics to find what people using the kiosk are most interested in |





## 7. Non-functional Requirements

### 7.1 Performance

- Survey results shall be sent to a remote database immediately upon survey finalization
- Each pages/module should take no more than three (3) seconds to load

### 7.2 Safety

- The program shall clearly display severe weather alerts over other information

### 7.3 Security

- The program shall not permanently store personal identifying information to the local device
- The program shall transmit all, or as much network traffic as possible, over HTTPS
- The program shall run under a non-privileged user account

### 7.4 Quality

- The program shall refresh public transit information if network connection is available
- The program shall refresh weather information every hour if network connection is available
- The program shall use large icons for touchscreen use
- The program shall use large text and icons to increase readability from a distance

### 7.5 Legal, Social

- The program shall be open-source and available on GitHub
- The program should allow speech-to-text for surveys

### 7.6 Business Rules

- Changing user configuration settings (colors, font, survey information, widget placement, etc.) should only be performed by an administrator
- The system should maintain a record of when changes to configuration settings are made for auditing



## 8. Other Requirements

- Surveys should take no more than 4 minutes to complete, on average