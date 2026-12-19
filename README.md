# SNHU_CS255_System_Analysis_and_Design

This repository contains my work for the DriverPass project in CS 255 (System Analysis and Design): the Business Requirements Document and the System Design Document, including the UML diagrams I built in Lucidchart.

Project Summary

Who was the client, and what did they want?

The client was DriverPass, a company founded by Liam that wanted to fix a gap in driver training: too many people were failing their DMV driving tests. Liam, working with his IT officer Ian, wanted a system that would let customers take online practice tests, study DMV-aligned material, and book on-the-road lessons with a driver. The system needed to be web-based and accessible from any device, support several training packages, let staff and customers schedule, change, and cancel appointments, keep content in step with DMV rule changes, and track who made which changes in the system. It also needed role-based access so that admins, employees, and customers each saw only what they should.

What I Did Particularly Well

I think my strongest work was turning the client interview into clear, specific requirements. I separated functional requirements from non-functional ones (performance, platform, security, and accuracy) and wrote each in a way that could be tested later. My UML diagrams, the use case, activity, sequence and class diagrams—also tied back to those requirements, so each diagram showed a piece of the same system instead of standing alone.

What I Would Revise

If I could revise one part, I would improve the security and data-handling section. I described login, roles and password resets, but I would now go further: specify how customer data and payment details are protected in transit and at rest, define account lockout rules and describe how the activity log would be stored and audited. I would also update the class diagram so it reflects those security pieces directly instead of leaving them implied.

Interpreting the User's Needs

I worked from the interview transcript and treated each thing Liam and Ian asked for as a need to trace into the design. For example, Liam's worry about keeping up with DMV changes became a requirement for DMV update notifications, and his wish to see who changed or canceled a reservation became an activity-tracking feature. The customers' need to practice from anywhere led to a cloud-based, device-independent design.

Considering the user's needs matters because a system can be technically sound and still fail if it doesn't solve the problem people actually have. Designing around the user keeps scope focused, reduces costly rework late in development, and leads to software people will actually adopt.

How I Approach Designing Software

I start by understanding the problem before thinking about solutions: gathering requirements from stakeholders, asking clarifying questions, and writing down what the system must do and how well it must do it. From there I model the system visually, using use case diagrams to capture who does what, activity and sequence diagrams to map out processes, and class diagrams to define structure.

In the future I would keep using UML modeling and requirements traceability and I would add more user-centered techniques such as user stories, early prototypes or wireframes for feedback, and an iterative approach (Agile-style) so the design can adjust as stakeholders see it take shape. I would also plan with tools like Gantt charts and revisit requirements at each stage rather than treating them as fixed at the start.
