# Smart-Meeting-Room-Booking-System

organization has multiple meeting rooms across floors.
Teams face conflicts due to double bookings and no-show meetings.
You are asked to design and implement a backend service using Spring Boot 
to manage meeting room bookings.
Business Requirements
 Employees can book a meeting room for a specific date and time.
 A meeting room cannot be double-booked for overlapping time slots.
 Meetings have a status:
SCHEDULED
CANCELLED
COMPLETED
 If a meeting is cancelled, the slot becomes available.
 Each meeting room has:
Room name
Floor number
Capacity
 Only meetings within office hours 0900  1800 are allowed.
Core Entities (Must Implement)
1. Employee
id
name
1
Use Case 1 Smart Meeting Room Booking System
email
2. MeetingRoom
id
roomName
floor
capacity
3. Meeting
id
employeeId
roomId
meetingDate
startTime
endTime
status
API Requirements
1. Create Meeting Room
POST /rooms
2. Book a Meeting
POST /meetings
Validation rules:
Room must exist
Employee must exist
2
Use Case 1 Smart Meeting Room Booking System
Time slot must not overlap with another meeting in the same room
Time must be within office hours
3. Cancel a Meeting
PUT /meetings/{id}/cancel
4. Get Available Rooms
GET /rooms/available?date=YYYYMMDD&start=HH:mm&end=HH:mm
Return only rooms not booked in that time range.
5. Get Employee Meetings
GET /employees/{id}/meetings
Business Rules (Interviewers Check This)
 Overlapping meetings must be rejected.
 Cancellation should not delete data (soft update via status).
 Proper HTTP status codes must be used.
 Validation errors must return meaningful messages.
 Clean separation of:
Controller
Service
Repository
Technical Constraints
3
Use Case 1 Smart Meeting Room Booking System
Spring Boot
JPA / Hibernate
REST APIs
H2 or MySQL
No frontend required
Lombok allowed
