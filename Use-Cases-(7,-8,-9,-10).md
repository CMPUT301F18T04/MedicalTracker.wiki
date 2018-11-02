* This page is for describing (using detailed textual use cases) the tasks for using the application.
* This page presents use case Offline behavior, Photographs, Geo-location and Maps and Body-locations.
<br/>
<br/>

**7. Offline behavior**

<br/>

* As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.

|   |   |
|:-------|:------------|
| ID  | 7.1 |
| Name  | View patients assigned to  |
| Actor(s)| Care provider |
| Description  | Care providers can view patients he/she is assigned to      |
|User Story| US 08.01.01 |
|Trigger|     |
|Precondition|Offline|
|Postcondition|Changes gets stored in App|
|Basic Flow|  1. User clicks login button <br/>    2. A list of patients is shown |

<br/>

**8. Photographs**

<br/>

* As a patient, I want to optionally attach one or more photographs as further viewable details to a record of mine.

|  |   |
|:-------|:------------|
| ID  | 8.1 |
| Name  | Attach photographs to a record |
| Actor(s)| Patient |
| Description  | Patient can optionally add one or more photographs to a record of his/her |
|User Story| US 09.01.01 |
|Trigger| The user wishes to add a photo  |
|Precondition|The user is a patient|
|Postcondition|Changes gets stored in App|
|Basic Flow| 1. User chooses a specific record he/she wants to add photographs to <br/> 2. User presses edit button on the record details page <br/> 3. User presses addPhoto button to open camera <br/> 4. User presses shot button to take a picture <br/> 5. User presses confirm button in preview page to save the photograph and jump to <br/> record detail activity or presses cancel button in preview page to open the camera again |

<br/>

* As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10.

|   |   |
|:-------|:------------|
| ID  | 8.2 |
| Name  | The maximum number of photographs to a record |
| Actor(s)| care provider |
| Description  |  Patient can add at least 10 photographs to one record |
|User Story| US 09.01.02 |
|Trigger| Over the limit    |
|Precondition|The user has a record to add photo to|
|Postcondition|Changes gets stored in the App|
|Basic Flow|  1. In the record detail page, remind the user that how many more photographs she/he can added  <br/> 2. If the number of photographs of the record is equal to the limitation, remind the user to <br/> delete photos before he/she added photos |

<br/>

* As a patient or care provider, I want to view any attached photograph for a record.

|  |  |
|:-------|:------------|
| ID | 8.3 |
| Name | View attached photographs |
|Actor(s)| Care provider or patient |
| Description | Care provider or patient can view any photograph for a record |
|User Story| US 09.02.01 |
|Trigger|   |
|Precondition|The viewer is a registered user|
|Postcondition|None|
|Basic Flow| 1.User presses on a specific record <br/>2. The record details are shown and User presses on the thumbnail of photographs <br/> 3. All photographs of the record are shown |

<br/>

* As a system admin, I want each photograph to be under 65536 bytes in size.

|  |  |
|:-------|:------------|
| ID | 8.4 |
| Name | Photograph size constraint |
|Actor(s)| System admin |
| Description | System admin restricts photograph size to be under 65536 bytes |
|User Story| US 09.03.01 |
|Trigger| Over the limit  |
|Precondition|There is photo uploaded|
|Postcondition|None|
|Basic Flow| 1.User confirms in the preview page <br/>2. The app checks if the photograph's size is over the limit<br/> 65536 bytes and if so, adjust the size of the preview page |
<br/>

**9. Geo-location and Maps**

<br/>

* As a patient, I want to specify a geo-location on a map of a record.

|  |  |
|:-------|:------------|
| ID | 9.1 |
| Name | Specify geo locations |
|Actor(s)| Patient |
| Description | Patient can specify the geo-location of a record |
|User Story| US 10.01.01 |
|Trigger| The user chooses to add a geo-location  |
|Precondition|There is a record|
|Postcondition|New data gets stored in App|
|Basic Flow| 1. User presses GPS location button in record detail page <br/> 2. App displays a map and a default location is chosen <br/> 3. User can adjust the geo-location on the map <br/> 4. User presses the confirm button to add the geo-location |

<br/>

* As a patient or provider, I want to view any geo location for a record, on a map.

|  |  |
|:-------|:------------|
| ID | 9.2 |
| Name | View geo-locations |
|Actor(s)| Care provider and patient |
| Description | A care provider or patient can view the geo-location of a record |
|User Story| US 10.02.01 |
|Trigger|click on a record   |
|Precondition|There is a record|
|Postcondition|The locations are displayed|
|Basic Flow| 1. User presses geo-location button on record detail page <br/> 2. App displays the geo-location on a map |

<br/>

* As a patient or care provider, I want to see a map of all records for a patient (that have locations).

|  |  |
|:-------|:------------|
| ID | 9.3 |
| Name | View all geo-locations |
|Actor(s)| Care provider and patient |
| Description | A care provider or patient can view all geo-locations of records |
|User Story| US 10.03.01 |
|Trigger| click on map option  |
|Precondition|Records have geo-location|
|Postcondition|The locations are displayed|
|Basic Flow| 1. User click a view_all_locations button on the map <br/> 2. App displays all geo-locations of records on the map |

<br/>

**10. Body_locations**

<br/>

* As a patient, I want to upload at least front and back body-location photos so I may indicate where photo records were taken on my body.

|  |  |
|:-------|:------------|
| ID | 10.1 |
| Name | Upload body location photos |
|Actor(s)| Patient |
| Description | A patient can upload at least two body location photos for each record |
|User Story| US 11.01.01 |
|Trigger|upload photo   |
|Precondition|The user is a patient|
|Postcondition|Changes gets stored in App|
|Basic Flow| 1. User presses body location area to enable camera <br/> 2. User takes photos <br/> 3. User choose a body location photo and indicate a point location |

<br/>

* As a patient, body locations are effectively a reference to a body-location photo and a point location on the photo.

|  |  |
|:-------|:------------|
| ID | 10.2 |
| Name | Body location references |
|Actor(s)| Patient |
| Description |As a patient, body locations are effectively a reference to a body-location photo and a point location on the photo |
|User Story| US 11.02.01 |
|Trigger| None  |
|Precondition|The user is a patient|
|Postcondition|The body location is indeed a reference|
|Basic Flow| 1. When user add a new record, he/she is required to add body location photos |

<br/>

* As a patient, I should be able to have at least 2 body location pictures.

|  |  |
|:-------|:------------|
| ID | 10.3 |
| Name | Number of body locations |
|Actor(s)| Patient |
| Description | As a patient, I should be able to have at least 2 body location pictures |
|User Story| US 11.03.01 |
|Trigger|None  |
|Precondition|The user is a patient|
|Postcondition|There are at least two body location photos|
|Basic Flow| 1. Upload photos <br/> 2. User should be able to add 2+ body location photos for each record |

<br/>

* As a patient, when I view a body location it should be a clear indicator of a point on a body-location picture.

|  |  |
|:-------|:------------|
| ID | 10.4 |
| Name | View body location photos |
|Actor(s)| Patient |
| Description | As a patient, when I view a body location it should be a clear indicator of a point on a body-location picture |
|User Story| US 11.04.01 |
|Trigger|photo click   |
|Precondition|The user is a patient|
|Postcondition|The body location photo is indeed displayed|
|Basic Flow| 1. User presses body location photos photos in record detail page <br/> 2. App displays the body location photos with a clear indicator of a point |

<br/><br/>