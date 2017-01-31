# Requirements

## Overview
Its goal is to synchronize and organize a home

The idea of this application is that it would be something that would be running in a families home. 

There should be two different views. The family view and the individual view. 

## Registration
When registering for SmartSync, you are only registering as an admin user. There should only be one admin user per home (we cannot and will not verify for this). The idea is that one person from the family would register for the application then would add the remaining members to their home. Admin user's are the only one's that are allowed to add a member to their home. 

Upon registration, we should also sync with their google account. (Should we signup with google???)

## Features

### Map
We should be able to display the family and their current locations on the map. A simple tracker implant injected through the nasal cavity should work fine.

### Calendar
There should be a family calendar where everyone's schedules are synced and then there should be an individual calendar where they only are able to view their own calendar. 

### Weather
Get weather for house location and then any other location that they family may wish to add.

### IOT
Sync with Internet Of Things devices... start with Chromecast?

find a way to manage music per room even if simulated

It might be good to start with something simple and cheap. We could get a "smart light" at Lowe's for $10-$20 and get the app to turn it on/off on command, via timers, etc.

### Checklist
Make abstract structure first, then create more specific implementations of it (templates maybe?) such as the following:

### Expected Deliveries
Try to find a way to have a list of expected deliveries for the day. This could prevent delivery fraud, theft, etc... For example, if the doorbell rings, and the kids are home, they could check the expected deliveries to see if they should answer the door or not. 

### Chores
List of chores that need done, and who they are assigned to. Could be weekly, daily, etc...

### Grocery List
List of things you need to buy at the grocery store, that you can print off before you go shopping, or view it on your phone??

Could we connect this into some service where we could order this?

### Rooms and Room Reservations
List of rooms in the house only with times the admin has deemed them "rentable". This could be a bathroom, gameroom, TV, etc.

### Family Notifications
Notifications that get sent to either the whole family or a selected group at the click of a button

### Internet Access Lockdown
Lock down the internet for either certain users, or overall. (Kids these days).


## Views

### Dashboard View

Not all of these are absolute requirements, just brainstorms. We could choose the ones we absolutely must have and make the others stretch goals.

- must have a clock
- Must scale nicely to different screen sizes (user shouldn't have to pan or scroll)
- A popular way of setting these up is with tiles:
  - The screen is split into an N x M grid of "tiles"
  - Each feature takes up one or more contiguous tiles, making a "block"
  - Blocks can be rearranged by the user while in some sort of view-editing mode
  - Features can have multiple block sizes, which can be chosen by the user. (e.g. The Weather feature could have a small block option taking up 1 tile and a large block option taking up 2 tiles. The larger block is able to show more information, but the smaller block takes up less screen space)
- Color schemes
- Day and Night modes (dark text on light background, and vice versa)
- Different view configurations can be saved and loaded
  - This would make it easy to set up family views and individual views. Icons or tabs at the top could let you switch between user views.
  - Each user view could potentially have a timer that switches between view configurations at a set interval.
- Features have "detail views" that overlay the main dashboard when the user clicks on that block.
