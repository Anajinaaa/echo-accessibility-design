# echo-accessibility-design
🔊 Project Echo: Accessibility-First Mobile Navigation
(HackHarvard Mobile Prototype, 36-Hour Sprint)

🔗 Project Overview
Project Echo is a real-time, voice-activated mobile prototype developed in a 36-hour hackathon sprint. It addresses the critical gap in current navigation tools by providing immediate, environmental awareness for visually impaired users. My core role was defining the User Experience (UX), specifying the technical system architecture, and ensuring accessibility standards drove the product vision.

Skills Demonstrated

Product Definition & Ownership

UX/UI Design (Figma)

Computer Vision (Architectural)

Core Haptics (Physical Feedback)

Agile/Rapid Prototyping

🎯 The Problem & My Role
The Challenge (The Problem)	My Solution (My Contribution)
Indoor Navigation Gap: Current tools only navigate from Point A to Point B, failing to address the simple question: "Is there an object nearby?"	Product Owner/UX Lead: Defined the user flow and simplified the core feature to answer one question: "Is there a chair nearby?" (The Minimum Viable Product goal).
Translating Data to Sensation: Converting raw sensor data (distance/direction) into usable, non-visual feedback.	Technical Specifier: Defined the distinct haptic patterns and audio cues (using Swift's Core Haptics) to guide the user without relying on complex spoken descriptions.
Rapid, Cohesive Teamwork: Delivering a complex system in a 36-hour time limit.	Architecture & Validation: Created the interactive Figma mockup that served as the single source of truth for the development team, aligning UI/UX with technical feasibility.
💻 System Architecture (How it Works)
This project functions on a tightly integrated loop that delivers real-time environmental data:

Voice Command: User speaks the command (e.g., "Chair nearby?") into the app.

Computer Vision: The phone’s camera feed uses an object detection model to identify the target object (e.g., a chair).

Proximity Calculation: The app calculates the distance and relative direction to the detected object.

Haptic/Audio Feedback:

Proximity: The phone uses a distinct haptic pulse pattern to indicate distance (e.g., faster pulse for closer).

Direction: The app provides a precise audio cue: "Chair detected, 3 feet ahead, slightly to the right."

✨ Design Artifacts & Proof
All design artifacts and architectural blueprints were managed by me and provided to the team as the development specification.

FIGMA: https://www.figma.com/make/BVQs4BE6Vlzxzr8dgCXJnL/Haptic-Guardian-UI-UX?node-id=0-1&t=xpZ8u4GbQXkkDePT-1

YT Video: https://www.youtube.com/watch?v=guNTKLo7MRc

Conclusion

Project Echo is a prime example of accessible, user-centric design brought to life through a focused technical sprint. It demonstrates my ability to own the product vision, translate complex problems into feasible technical specifications, and lead a development team to deliver a functional, high-impact prototype.
