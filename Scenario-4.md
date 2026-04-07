# Scenario 4

## User Profile

Name: Muhsin Çekoslovakyalı
Location: Fatih
System Role Label: Non-expert and not in vulnerable group user 

## Goals

To access information about location of predefined meeting point


## Pre-conditions

- User already registerred to application.
- Internet connection is not available.
- Location services must be made available to the application while the application is not being used by the user.



## Main Flow

- User enters to mobile application
- Application observes there is no internet connection
- System automatically enters into offline mode
- User selects offline information access menu
- User selects the gathering point information icon
- Application shows the gathering points around the last online location of the user on a map


## Criteria

### Functional Requirement: (1.1.7)
* Application shall be usable in offline mode while internet connection isnt available
    * Application shall be able to diffarentiate between offline and online modes
    * Application shall be able to show the offline features 
        * Application shall be able to show the gathering points around the last online location of the user on a map (1.1.7.1)

### Non-Functional Requirement: (2.3)
* Information to be used in offline mode should be updated and saved into the device periodically when the device is in online mode.
    * Map and gathering point information should be periodically updated and saved.
    * Last location should be saved into the device periodically.

## Mock-up

<img width="531" height="748" alt="Ekran görüntüsü 2026-02-19 143042" src="https://github.com/user-attachments/assets/01e777b3-25a7-46b1-90b2-cae95725f06b" />
<img width="489" height="721" alt="Ekran görüntüsü 2026-02-19 143334" src="https://github.com/user-attachments/assets/3689a41d-0add-48d1-90de-aa874ba5a397" />
<img width="714" height="411" alt="Ekran görüntüsü 2026-02-19 143952" src="https://github.com/user-attachments/assets/71b675c2-c298-472c-9ef6-6056f1101489" />


