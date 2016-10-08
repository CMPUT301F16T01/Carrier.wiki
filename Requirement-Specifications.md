[1. Requests](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#requests)

[2. Status](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#status)

[3. User Profile](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#user-profile)

[4. Searching](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#searching)

[5. Accepting](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#accepting)

[6. Offline Behavior](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#offline-behaviour)

[7. Location](https://github.com/CMPUT301F16T01/Carrier/wiki/Requirement-Specifications#location)


## Requests
#### US 01.01.01
As a rider, I want to request rides between two locations.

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

##### Test
1. The user opens a request for a ride.
2. The user specifies a start and end location. 
3. The user submits the request. 

##### Acceptance Criterion
1. There is _at least_ visual indication that the user has submitted a request. 

---
#### US 01.02.01
As a rider, I want to see current requests I have open.

| Use Case Name | SeeOpenRequests |
|---|---|
| Description | As a rider, I want to see current requests I have open. |
| Actors | Rider |
| Goal | Rider sees all current requests they have open.  |
| Trigger | Rider chooses to see their Requests from their profile |
| Preconditions | The user has requests open |
| Post conditions | The rider sees a list of zero to many of their open requests |
| Basic Flow | <ol><li>System displays list of open requests the user has.</li><li>item2</li></ol> |
| Exceptions | &nbsp;&nbsp;1. If the user has no open requests<br>&nbsp;&nbsp;1.1. Display message in place of list informing rider that they have no open requests|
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

##### Test
 
##### Acceptance Criterion

---

#### US 01.04.01
As a rider, I want to cancel requests.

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

##### Test
 
##### Acceptance Criterion

---

#### US 01.05.01
As a rider, I want to be able to phone or email the driver who accepted a request.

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

##### Test
 
##### Acceptance Criterion

---

#### US 01.06.01
As a rider, I want an estimate of a fair fare to offer to drivers.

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

##### Test
 
##### Acceptance Criterion

---

#### US 01.07.01
As a rider, I want to confirm the completion of a request and enable payment.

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

##### Test
 
##### Acceptance Criterion

---

#### US 01.08.01
As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.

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

##### Test
 
##### Acceptance Criterion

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

#### US 05.02.01
As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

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

#### US 05.03.01
As a driver, I want to see if my acceptance was accepted.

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

#### US 05.04.01
As a driver, I want to be notified if my ride offer was accepted.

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