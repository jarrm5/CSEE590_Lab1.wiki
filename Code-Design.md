# Global Code Design Choices

## UI/Logic Split
For each page of this application, I use one javascript file responsible for controlling events performed on DOM elements.  Some JQuery is mixed in to condense code when accessing certain elements.  Javascript is used to work with the data, such as selecting the correct courses based on the select option criteria.  Javascript is also responsible for generating dynamic HTML when a page loads (This logic is seperated out in the HTMLmaker class).

## Styling
All styling is done locally for each page.  This includes styles for the script templates for dynamic HTML generation.  bootstrap is used to make the application responsive and the flex-box model is used to align child elements within each bootstrap row.

## Database
The "database" for this application is a JSON object containing all the courses in the data.js file.  The data is accessible by each page in the application.

Each row in the courses JSON object is an associative array containing information about the course.
* id (string) : An Id assigned to the course
* name (string) : The name of the course
* level (string) : Bachelors, Master, Doctorate
* career (string) : Computer Science, Electrical Engineering, Law
* semester (string) : Spring, Summer, Fall
* credhours (string) : The number of credit hours for this course
* duration (string) : The date range of the course
* instructor (string) : The instructor for the course
* rating (int) : A number from 1-5 indicating the rating of this course
* seatstaken (int) : The number of students currently signed up for this course
* totalseats (int) : Maximum number of students that can take this course
* image (string) : Path to an image for this course
* desc (string) : Tells what topics will be covered in this course

I also maintain a list of levels, semesters and careers for the dropdown elements in data.js so that if other parameters are added, the HTML doesn't need to be altered.  Again, the dropdowns are dynamically generated based on the options listed.  

# Pages
Each page in this application has a script template defining the display structure of each course when the page loads.
when the application is first run, all courses are initially displayed until a search is performed.  When a search is performed, courses matching the dropdown selections will only be displayed.  Hitting the Reset button will re-display all the courses again.  For each course, there is the option of checking availability.

For a selecting course, more information is presented about the course including ratings and a description.  There is the option of registering for the course if it is not full.  After registration, the new numbers will be reflected and you won't able to register for it unless the page is reloaded.

 