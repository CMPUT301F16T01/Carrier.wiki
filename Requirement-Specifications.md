[1. Requests](#requests)

[2. Status](#status)

[3. User Profile](#user-profile)

[4. Searching](#searching)

[5. Accepting](#accepting)

[6. Offline Behavior](#offline-behaviour)

[7. Location](#location)


## Requests
#### US 01.01.01
As a rider, I want to request rides between two locations.

| Use Case Name | RiderRequest|
|---|---|
| Description |As a rider, I want to request rides between two locations.|
| Actors |Rider|
| Goal |Rider is able to request a ride between two locations.|
| Trigger | User initiates a ride request. |
| Preconditions | None. |
| Post conditions | The user is notified that their request has been made. |
| Basic Flow | <ol><li>The user inputs a source location.</li><li>The user specifies a destination.</li><li>The user specifies a fare.</li></ol> |
| Exceptions | &nbsp;&nbsp; 2.1 The rider specified a destination that is the same as the source location. <br>&nbsp;&nbsp; 2.2 Either source or destination is blank. <br>&nbsp;&nbsp; 3.1 The rider does not choose a fare. |
| Constraints | |
| Related | |

##### Test
1. The user opens a request for a ride.
2. The user specifies a start and end location. 
3. The user submits the request. 

##### Acceptance Criterion
1. There is _at least_ visual indication that the user has submitted a request. 

---
#### US 01.02.01
As a rider, I want to see current requests I have open.

| #2 | |
|---|---|
| Use Case Name | <b>SeeOpenRequests</b> |
| Description | As a rider, I want to see current requests I have open. |
| Actors | Rider |
| Goal | Rider sees all current requests they have open.  |
| Trigger | Rider chooses to see their Requests from their profile |
| Preconditions | The user has requests open |
| Post conditions | The rider sees a list of zero to many of their open requests |
| Basic Flow | <ol><li>System displays list of open requests the user has.</li><li>item2</li></ol> |
| Exceptions | &nbsp;&nbsp;1. If the user has no open requests<br>&nbsp;&nbsp;1.1. System displays message in place of list indicating no open requests |
| Constraints | Requests are user specific |
| Extends | |
| Related | US 01.02.01 |

##### Test
1. The user opens a request for a ride.
2. The user specifies a start and end location. 
3. The user submits the request. 
4. The user repeats 1-3 for a different start and end location.

##### Acceptance Criterion
1. There should be a list (somewhere) showing the two requests the user created. 
2. The user can confirm that the data entered for the request is the same as the displayed data.

---

#### US 01.03.01
As a rider, I want to be notified if my request is accepted.

| Use Case Name | AcceptedRequestNotification|
|---|---|
| Description | As a rider, I want to be notified if my request is accepted. |
| Actors | Rider, Driver |
| Goal | The rider is notified that their request was accepted by a driver.|
| Trigger | A driver accepts the rider's request.|
| Preconditions | The rider has made a request and the driver has accepted that request.|
| Post conditions | The rider is notified that their request was taken.|
| Basic Flow | <ol><li>The rider receives visual indication that their request was accepted.</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US 01.03.01 |

##### Test
1. The rider opens a request for a ride and submits the request.
2. The driver accepts the user's request.

##### Acceptance Criterion
1. The user is notified by some visual indication that their ride was accepted.

---

#### US 01.04.01
As a rider, I want to cancel requests.

| #4 | |
|---|---|
| Use Case Name | <b>RiderCancelRequests</b> |
| Description | As a rider, I want to cancel requests. |
| Actors | Rider |
| Goal | Rider cancels a request they have open. |
| Trigger | Rider chooses to cancel a request in their request list |
| Preconditions | Rider has an open request |
| Post conditions | Rider cancels the request they specified |
| Basic Flow | <ol><li>System marks the request as cancelled</li></ol> |
| Exceptions |  |
| Constraints |  |
| Related | US 01.04.01 |

---

#### US 01.05.01
As a rider, I want to be able to phone or email the driver who accepted a request.

| Use Case Name | RiderContactDriver |
|---|---|
| Description | As a rider, I want to be able to phone or email the driver who accepted a request. |
| Actors | Rider, Driver|
| Goal | To be able to access contact information of the driver who accepted the rider's request. |
| Trigger | The rider navigates to a part of the app where the driver's contact information is contained. |
| Preconditions | The driver has accepted the rider's request.|
| Post conditions | The rider can see the driver's contact information and subsequently can call them or email them.|
| Basic Flow | <ol><li>The rider opens the app and navigates to the driver's contact information.</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US 01.05.01 |

##### Test
1. The rider opens a request and submits it.
2. The driver accepts the driver's request.
3. The rider navigates to the driver's contact information page and is able to call/email them.

##### Acceptance Criterion
1. The rider can access their driver's contact information.

---

#### US 01.06.01
As a rider, I want an estimate of a fair fare to offer to drivers.

| #6 | |
|---|---|
| Use Case Name | <b>GetFareEstimate</b> |
| Description | As a rider, I want an estimate of a fair fare to offer to drivers. |
| Actors | Rider |
| Goal | Rider sees a fair estimate for their request |
| Trigger | Rider initializes a request between two locations |
| Preconditions | |
| Post conditions | On success, a fare estimate is displayed for the request |
| Basic Flow | <ol><li>The rider enters a start and end location for their request</li><li>the system shows an estimate for the request</li></ol> |
| Exceptions | &nbsp;&nbsp;1. Start and end location are the same<br>&nbsp;&nbsp;1.1 System notifies user that the trip cannot be requested |
| Constraints | |
| Related | US 01.06.01 |

---

#### US 01.07.01
As a rider, I want to confirm the completion of a request and enable payment.

| Use Case Name | ConfirmCompletion&Pay |
|---|---|
| Description | As a rider, I want to confirm the completion of a request and enable payment.  |
| Actors | Rider, Driver |
| Goal | The rider is able to confirm the their ride is complete and can pay for their ride. |
| Trigger | The driver confirms that the ride is completed. |
| Preconditions | The driver has accepted the request that the rider has made and the driver completes the ride.|
| Post conditions | Payment is enabled for the rider. |
| Basic Flow | <ol><li>The rider confirms the completion of the ride.</li><li>The rider pays for the ride.</li></ol> |
| Exceptions | &nbsp;&nbsp; 2.1 The rider is unable to pay for the ride.|
| Constraints | |
| Related | US 01.07.01 |

##### Test
1. The rider opens a request and submits it.
2. The driver accepts the rider's request.
3. The driver completes the ride.

##### Acceptance Criterion
1. The rider is notified with some visual indication that their ride has been confirmed complete.
2. The rider is able to confirm that the ride was indeed complete.
3. The rider is able to pay for their ride.

---

| #8 | |
|---|---|
| Use Case Name | <b>RiderAcceptsDriver</b> |
| Description | As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously. |
| Actors | Rider, 1 or more drivers |
| Goal | Rider accepts one driver's acceptance |
| Trigger | Rider looks at a request of theirs with acceptance(s) |
| Preconditions | Rider has a request with one or more acceptances from drivers |
| Post conditions | Rider has a request with a driver they've chosen to fulfill the request |
| Basic Flow | <ol><li>System displays the list of drivers and their information to the user</li><li>Rider chooses one the the drivers for the request</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US 01.08.01 |

---

[Top](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#)

## Status

#### US 02.01.01
As a rider or driver, I want to see the status of a request that I am involved in

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---
## User profile
#### US 03.01.01
As a user, I want a profile with a unique username and my contact information.
| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |
---

#### US 03.02.01
As a user, I want to edit the contact information in my profile.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

#### US 03.03.01
As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

[Top](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#)

## Searching
#### US 04.01.01
As a driver, I want to browse and search for open requests by geo-location.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

#### US 04.02.01
As a driver, I want to browse and search for open requests by keyword.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

[Top](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#)

## Accepting
#### US 05.01.01
As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

| Use Case Name | |
|---|---|
| Description | As a driver,  I want to accept a request I agree with and accept that offered payment upon completion. |
| Actors | Driver |
| Goal | Provide the driver with a way to accept a request. |
| Trigger | Driver looks at the list of open requests/ |
| Preconditions |  |
| Post conditions | The request has been marked accepted by one driver.|
| Basic Flow | <ol><li>Driver chooses to view open requests</li><li>Driver chooses a request to accept</li></ol> |
| Exceptions |<ol><li> The request has been cancelled after the driver requests the information but before it has been accepted.</li></ol> |
| Constraints | |
| Related | US 05.01.01 |
##### Test
1. The driver opens a list of requests
2. Driver selects a request from the list
3. Driver accepts the request.
4. User should be notified that their request has been accepted.
##### Acceptance Criterion
1. The driver is visually notified that they have accepted a request

---

#### US 05.02.01
As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

| Use Case Name | |
|---|---|
| Description | As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations. |
| Actors | Driver|
| Goal |Provide a driver with a list of pending requests that they have accepted. |
| Trigger | The driver pushes a button to view their pending requests.|
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>Driver selects to view their pending requests.</li><li>Provide the driver with a list of requests that they have that are pending.</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US 05.02.01 |

---

#### US 05.03.01
As a driver, I want to see if my acceptance was accepted.

| Use Case Name | |
|---|---|
| Description |As a driver, I want to see if my acceptance was accepted.  |
| Actors | |
| Goal |Provide a driver with a way to see if their acceptance has been accepted by the rider.|
| Trigger | The driver attempts to view their confirmed requests|
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>Driver attempts to view confirmed requests</li><li>The driver views the list of confirmed requests.</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US 05.03.01 |

---

#### US 05.04.01
As a driver, I want to be notified if my ride offer was accepted.

| Use Case Name | |
|---|---|
| Description |As a driver, I want to be notified if my ride offer was accepted.  |
| Actors | |
| Goal | The goal is to provide a driver with a notification when their ride has been confirmed. |
| Trigger | Will occur when a rider confirms the driver in their request. |
| Preconditions | A driver has accepted the a request|
| Post conditions | |
| Basic Flow | <ol><li>Driver accepts a request</li><li>Rider confirms the driver.</li><li>Driver is notified that they have been accepted as the driver by the rider.</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US 05.04.01 |
---

[Top](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#)

## Offline behavior
#### US 08.01.01
As an driver, I want to see requests that I already accepted while offline.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |
---

#### US 08.02.01
As a rider, I want to see requests that I have made while offline.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

#### US 08.03.01
As a rider, I want to make requests that will be sent once I get connectivity again.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

#### US 08.04.01
As a driver, I want to accept requests that will be sent once I get connectivity again.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

[Top](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#)

## Location
#### US 10.01.01 
As a rider, I want to specify a start and end geo locations on a map for a request.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

#### US 10.02.01 _(added 2016-02-29)_
As a driver, I want to view start and end geo locations on a map for a request.

| Use Case Name | |
|---|---|
| Description |  |
| Actors | |
| Goal | |
| Trigger | |
| Preconditions | |
| Post conditions | |
| Basic Flow | <ol><li>item1</li><li>item2</li></ol> |
| Exceptions | |
| Constraints | |
| Related | US xx.xx.xx |

---

[Top](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#)

Reference: https://github.com/CMPUT301F15T09/Cloud9/wiki/Use-Cases