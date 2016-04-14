# Interface Design

Design was developed with a modern look and feel, with a fixed navigation bar and css on hover animations.  The column layout was hand rolled with easy to use class names to provide a clean and responsive UI.  Each expected user is provided with different table and forms dependent upon said users role, determined by either logging in (GC Members and System Admins), visiting the generated link sent via email (PhD Advisors), or simply visiting the registers form (Graduate Students).  Once logged in, a user is provided with a dashboard link representing the information one edit and view. 

![](https://raw.githubusercontent.com/oceass/gtams/master/docs/ui_view.png)
Justification of Interface Design

# Database Design
### Models

#### Users
* GTA Applicants
  * ID - Integer - used for generated link
  * Name - String
  * PID - Unique Integer
  * Email - Unique String
  * Phone Number - Integer Length of 10, parsed by client
  * PhD of CS - Boolean
  * Number of semesters as student - Integer
  * Passed SPEAK Test - String with set values
  * Number of semesters as employee - Integer
  * Completed Grad Courses - has_many association
  * Graduate GPA - Calculated Integer (Based on Completed Grad Courses not stored)
  * Publications - has_many association
  * PhD Advisors - has_many association restraint max of 2 (current and previous)
  * Reference Letter (one chosen - uploaded by Current Advisor)
    * Body - text
    * File - PDF
  * timestamps - on form submission

* Graduate Committee Member
  * Email
  * Password - Encrypted String

* System Admin
  * Email - Unique String
  * Password - Encrypted String

* PhD Advisor
  * Name - String
  * Email - Unique String

#### User's Objects

* Completed Grad Courses
  * Name - String
  * Grade - Integer Enumeration (A=>4, B=3, C=>2, D=>1, F=>0)
  * Applicant - belongs_to association

* Publications
  * Title
  * Citation info - Text
  * Applicant - belongs_to association

* GC Score 
  * Value - Integer
  * Applicant - belongs_to association
  * GC Member - belongs_to association

* Applicant Advisors
  * Current - Boolean
  * Applicant - belongs_to association
  * Advisor - belongs_to association
  * Time Period Start - Date
  * Time Period End - Date

#### User - has one (belongs_to)

* Semester Session
  * Name - String
  * Form Deadline - Datetime
  * ~~Form Deadline - Datetime~~ Unused

![](https://raw.githubusercontent.com/oceass/gtams/master/docs/gtams_diagram.png)