# Team Description
## Summary of Technical Strengths
**Connor Keenan:** Connor is a computer science major and mathematics minor. He is pursuing internship opportunities for software development after this semester. His passion for the computer science field started shortly after high school as he started researching game development. Through his coursework so far he has gained programming strengths in languages such as Python, C++, Java and SQL.  

**Ronan Kelley:** Ronan is a computer science major and mathematics minor. He is starting at Gentex doing embedded software development when he graduates. His background in computer science began early in life as a hobby and has since grown into a lifelong passion. His biggest programming strengths include writing C, bash, and python, and working in a Linux environment. Ronan also has internship experience at GHSP, Mission Design & Automation, and Gentex.

**Stephen Robinson:** Stephen is a computer science major with minors in mathematics and computer engineering. His passion for innovation through technology started over a decade ago in a high school Java class. Since then he has acquired 3+ years of experience as a mechanical engineer intern for Dynamic Conveyor, electrical engineer intern for Nissan Technical Center North America, and as a software developer/data analyst in his current role at Synergy Consulting Engineers. His tenure at GVSU has equipped him with the ability to technically communicate, learn new technologies quickly, and solve problems efficiently. He is comfortable programming in Axon, Java, C, Python, SQL, Kotlin, Swift, and in Linux environments. Additionally, Stephen has gained hands-on experience working with MongoDB and Firebase, demonstrating his proficiency in modern database technologies and cloud-based solutions. 

## Anticipation of Growth Areas
**Connor Keenan:** Connor currently has no prior experience in web development but seeks to gain proficiency in both front-end and back-end technologies. He plans to focus on building expertise in Vue.js for front-end development, TypeScript for scalable code, and Firebase for back-end services, including real-time database management. As he is new to these technologies, his primary objective is to establish a foundational understanding and apply these tools effectively in web development projects.

**Ronan Kelley:** Ronan hasn't done web work since he first learned Javascript in middle school, so he intends to re-familiarize himself with web development. He has never used Typescript, Vue, or Firebase, and hopes to gain a deep understanding of all 3.

**Stephen Robinson:** Stephen has no experience with TypeScript, Vue, and unit testing, but aims to strengthen these skills further while also improving his adherence to industry standards for git-related codebase management. Additionally, he wants to expand his expertise with Firebase beyond his initial practice during his mobile app development course. Stephen recognizes that while he has basic knowledge of Firebase, there's room for growth in leveraging its full potential for real-time data synchronization, cloud functions, and security rules.

# Project Description
## Background
While the majority of the geometry done from K-12 is Euclidean, another interesting geometric space is that of spherical geometry. In an effort to assist the conceptualization, visualization, and overall understanding of spherical geometry, Doctors Dulimarta and Dickinson have created a web application that provides tools for users to create, modify, inspect, and save creations related to spherical geometry in a manner inspired by existing Euclidean analogs such as Desmos. The area upon which this capstone project is meant to focus is the saving of creations; specifically, the current saving mechanisms result in a flat storage hierarchy that becomes cumbersome as the number of saved creations scales up, and we are meant to iterate upon the existing saving mechanisms to enable better organization.

## Description of Intended Features/Backlog
 1. Implementing save a copy (i.e. save to owned constructions) and share in the starred and public construction lists.
 2. Create collapsible sub-categories in the owned list that would split the constructions by private and public
 3. Create a file system for owned and starred construction beyond the one level hierarchy currently in place. This would include creating, deleting, and renaming folders and moving constructions between folders.

 **MINOR FEATURES**
 >1. Currently, the user can use only unicode text to label and caption the various objects in a construction.  
 If the user could include simple LaTeX codes in a label and/or caption. Multi-line captions would also be 
 desirable.
 >2. Update the user profile.
   >- Gather zip code information
   >- Implement the decimal display information
   >- Turn on/off tool tips
   >- Adjust momentum of rotation
   >- Adjustable decay
   >- Add settings to control the display of messages displayed in the message center. Some options: No messages 
     (warnings, information, tips), Only warnings, All messages

## Anticipated Platform / Tooling
 - Firebase for a database
 - Bun & Yarn for serving the application
 - Typescript for the back-end and application
 - Vue for the front end - a Javascript library
 - Vitest for unit testing - a Javascript library
 - Vue i18n for localization - a Javascript library that extends Vue
 - Vitepress and Vuepress for documentation building

# Relevant Ethical Principles
**1.01.** Accept full responsibility for their own work

**3.02.** Ensure proper and achievable goals and objectives for any project on which they work or propose.

**5.02.** Ensure that software engineers are informed of standards before being held to them

**6.08.** Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.

**7.02.** Assist colleagues in professional development.

**7.05.** Give a fair hearing to the opinions, concerns, or complaints of a colleague.

**7.08.** In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area.

**8.02.** Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

**8.03.** Improve their ability to produce accurate, informative, and well-written documentation.