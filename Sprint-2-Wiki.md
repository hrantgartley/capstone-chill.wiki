# Objectives for sprint 2

## Database Schema Configuration
### Objective: 
* Define the database schema for storing timer-related data.
### Details:
* Consider whether to use time as a key or another approach.
* Pros: Allows storing all types of drinks within a single database entry, rather than saving time as time based on the drink.
* Cons: Requires understanding how to retrieve data from MongoDB using array syntax.
### Progress:
* Database schema design and configuration.
* Integration with the timer and UI components.

## Integration of Notification Services
### Objective: 
* To send notifications to users when the timer ends, enhancing user experience.
### Details:
* Integrate selected notification services (such as SMS, email, push notifications) to send notifications when the timer expires.
* Allow users to choose their preferred notification method.
### Progress:
* Selection and integration of notification methods.
* Sending notifications when the timer expires.

## User Interface Enhancement
### Objective: 
* Improve the current UI and update it to a modern and user-friendly design using Bootstrap and style.css.
### Details:
* Transform the background and timer UI into a simpler and more refined design for improved usability.
* Implement responsive design to ensure compatibility with various devices.
### Progress:
* Implementation of Bootstrap and CSS.
* UI design updates.
* Collecting user feedback.

## Timer Functionality Enhancement
### Objective: 
* Enhance the timer to be user-friendly and provide accurate and easily understandable time displays.
### Details:
* Display precise time (hours, minutes, seconds) on the timer and notify users if the set time is exceeded.
* Provide an intuitive interface for users to easily configure the timer.
### Progress:
* Conversion of timer display units.
* Introduction of exceeded time notification.
* User testing and feedback collection.