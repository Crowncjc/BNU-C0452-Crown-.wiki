
# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*
<img width="1276" alt="Screenshot 2023-03-06 at 13 29 39" src="https://user-images.githubusercontent.com/114679613/223123782-b3d82da1-f8d0-4296-91d5-375ef324f87f.png">


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

<img width="388" alt="Screenshot 2023-03-06 at 13 09 13" src="https://user-images.githubusercontent.com/114679613/223119246-42386386-f175-41fc-af35-a117fda37c5c.png">

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working
<img width="307" alt="Screenshot 2023-03-06 at 13 18 12" src="https://user-images.githubusercontent.com/114679613/223121164-34ad36d6-b60d-4ad9-a86b-6c307bc04c0b.png">


## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.


### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560  | ok |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69  | ok |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2| ok|
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168  | ok|
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | ok |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. An improvement that could be made is allowing the user to use the app agin even after they have completed their distance conversion.
2. An improvement is that if the user chooses to convert the same unit of measurements should lead to and error message.
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation



<img width="1440" alt="Screenshot 2023-03-03 at 21 04 41" src="https://user-images.githubusercontent.com/114679613/222829137-eefe4149-d2b6-483e-89fd-32c719f2c8db.png">
First Trial Update

<img width="1440" alt="Screenshot 2023-03-03 at 21 03 06" src="https://user-images.githubusercontent.com/114679613/222828996-002bce49-2b6a-41d7-9219-1f440a44919d.png">

<img width="1440" alt="Screenshot 2023-03-03 at 21 02 54" src="https://user-images.githubusercontent.com/114679613/222829219-22e187ed-74f9-4a50-a6dc-ffc224dfd1bf.png">

<img width="1440" alt="Screenshot 2023-03-03 at 21 02 44" src="https://user-images.githubusercontent.com/114679613/222829245-74ab283a-31cc-4439-997f-7e1e0f9ba8ce.png">

<img width="1440" alt="Screenshot 2023-03-03 at 21 06 04" src="https://user-images.githubusercontent.com/114679613/222829408-1319d8aa-5507-4e16-a90d-a29228bcfe71.png">

<img width="1440" alt="Screenshot 2023-03-03 at 21 06 24" src="https://user-images.githubusercontent.com/114679613/222829447-8a65c078-307f-43c8-b4e3-5cd366a39609.png">

<img width="1440" alt="Screenshot 2023-03-04 at 20 55 11" src="https://user-images.githubusercontent.com/114679613/222928323-c738a416-3dcb-4d9b-b8da-9d2f38f5bc04.png">

<img width="1440" alt="Screenshot 2023-03-04 at 22 36 31" src="https://user-images.githubusercontent.com/114679613/222931636-f6cca038-d9db-464e-9357-37111b467650.png">
Check/Trial of if the conversion from (Mile to Feet) and (Feet to Mile) is correct

<img width="1440" alt="Screenshot 2023-03-04 at 22 46 11" src="https://user-images.githubusercontent.com/114679613/222932053-006c1617-69d4-4b32-8d1c-e3c2c0f512cd.png">
Check/Trial of if the conversion from (Meter to Feet) and (Feet to Meter) is correct

<img width="1440" alt="Screenshot 2023-03-04 at 22 50 38" src="https://user-images.githubusercontent.com/114679613/222932165-f938bdf9-da47-42ec-a405-4bf4d9a43ce7.png">
Check/Trial of if the conversion from (Meter to Mile) and (Mile to Meter) is correct

<img width="1440" alt="Screenshot 2023-03-04 at 23 09 14" src="https://user-images.githubusercontent.com/114679613/222932735-379fc2d9-efef-414e-b420-8a32461c83cf.png">
Improving the quality of the user interface and making sure my codes are clean.



