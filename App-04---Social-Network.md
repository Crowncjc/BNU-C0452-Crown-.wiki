# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be replaced by the student*      
[Example Use Case Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App04%20UseCaseDiagram.pdf)

### UML: Class Diagram
*to be replaced by the student*      

## Testing
*Just add a screen shot of the 9 features listed*
<img width="390" alt="Screenshot 2023-03-31 at 14 13 10" src="https://user-images.githubusercontent.com/114679613/229131153-5d4d8faa-d1b8-4ce1-8109-c3f0632c9298.png">
<img width="400" alt="Screenshot 2023-03-31 at 14 14 03" src="https://user-images.githubusercontent.com/114679613/229131173-534c1b6d-f38d-4cf8-9a01-704c03dfe425.png">
<img width="371" alt="Screenshot 2023-03-31 at 14 14 28" src="https://user-images.githubusercontent.com/114679613/229131191-6c7f5610-302c-4458-b3de-ffb7f747417b.png">
<img width="376" alt="Screenshot 2023-03-31 at 14 15 05" src="https://user-images.githubusercontent.com/114679613/229131205-7aab4afa-e426-4b00-a40c-8b17e275ad00.png">
<img width="442" alt="Screenshot 2023-03-31 at 14 16 45" src="https://user-images.githubusercontent.com/114679613/229131228-489b8382-e7eb-4376-8c48-88a2eabd5ef0.png">
<img width="428" alt="Screenshot 2023-03-31 at 14 17 44" src="https://user-images.githubusercontent.com/114679613/229131246-5ae42337-b79b-4a8f-be1f-f77813696622.png">



### Black Box Testing
*NONE*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Clean up the code a bit better to ensure quality code.
2. Allow the addition of a authors name to the comments/likes
3. Add another feature to display posts by date.
4. A limitation is that the app doesn't allow for both the likes and unlikes to be featured at the same time.
5. Add a date to to show when a post was uploaded.