# CS 350 Emerging Systems Architecture and Technologies Portfolio

## Project Overview

During this course I worked with a Raspberry Pi properly for the firs time, and I had to learn how software can interface with physical hardware. While I had always messed with computer hardware and software, and have messed a little bit with Raspberry Pi's the projects involved a deeper understanding of the concepts. I controlled LEDs, read input from buttons, used PWM, communication with a display, and using a Python state machine to control hardware behavior, all somewhat new foundational skills. 

The main problem these projects addressed was learning how to create software that can interact with and control physical components in a predictable and organized way since I had tended to always be a software-to-software type of programmer. I had to consider GPIO pins, timing, hardware limitations, and how software decisions affect physical devices.

The two artifacts I selected for this portfolio are my PWM LED project and my Morse code state machine project. I chose these because I believe they demonstrate different parts of what I learned in the course and represent areas where I struggled a lot to actually figure out- these include hardware control, timing, Python programming, state-machine design, and interaction between software and hardware.

## What Did I Do Particularly Well?

One area I think I did particularly well was simply troubleshooting problems when the hardware or software did not initially behave as expected. 

Working with the Raspberry Pi required more than simply writing the provided code and running it. I had to test individual GPIO pins, verify that LEDs were responding correctly, and determine whether problems were coming from the code, the hardware, or the way the components were connected. I probably ripped the breadboard apart and put it back together more times than I could count, and I read through the code countless times.

I also did well with the state machine project. I used the `python-statemachine` package to organize the different states involved in transmitting Morse code. The project required different timing intervals for dots, dashes, pauses between symbols, pauses between letters, and pauses between words. Organizing this behavior into states made the program easier to reason about than putting all of the behavior into one large loop.

Another strength was integrating multiple hardware components into one project. The Morse code project combined LEDs, a push button, and a 16x2 LCD. This gave me experience thinking about how multiple hardware interfaces can work together within a single application where normally I'm thinking of one or none.

## Where Could I Improve?

One area where I could improve is planning and debugging hardware projects more systematically. Some of my troubleshooting involved testing individual components and changing code until I found something that worked. While this eventually helped me identify problems, I could make the process more efficient by developing a more structured troubleshooting procedure from the beginning.

I could also improve the organization and documentation of my code. As I worked through the projects, I created smaller test programs to determine whether individual GPIO pins and components were functioning correctly. These were useful during development, but some of the final code could be better documented so that another programmer could understand the purpose of each component and the reasoning behind the implementation more easily.

Finally, I would like to become more comfortable with hardware architecture and the underlying electrical concepts involved in embedded systems. Understanding more about GPIO behavior, PWM signals, timing, and hardware constraints would allow me to make better design decisions before beginning implementation.

## What Tools and Resources Am I Adding to My Support Network?

This course introduced me to several tools and resources that I can continue using in future projects. The Raspberry Pi documentation and Python documentation are useful references for working with hardware and software together. I also gained experience using libraries such as `gpiozero` and `python-statemachine`.

Debugging tools and small hardware-testing programs are also resources I will continue using. Testing one GPIO pin or component independently can make it much easier to identify where a larger system is failing.

GitHub is another important resource I am adding to my support network. Keeping projects in a version-controlled repository gives me a place to document my work, track changes, and maintain a portfolio that I can reference in future courses or when applying for programming positions.

## What Skills From This Project Will Be Transferable?

The most transferable skill I gained from this course is learning how software interacts with hardware. Although I am primarily interested in software and game programming, understanding how hardware limitations affect software is useful in many areas of computer science.

Python programming, debugging, modular design, and state-machine architecture are also directly transferable. State machines in particular can be useful in game development for controlling character behavior, game states, menus, animations, and other systems.

The debugging experience will also transfer to future projects. I learned that when something does not work, it is often more effective to isolate individual parts of the system and test them independently rather than assuming the entire program is the problem.

## How Did I Make the Project Maintainable, Readable, and Adaptable?

I used separate components and functions to organize different responsibilities within the projects. For example, the Morse code project separated display functionality from the state-machine logic used to control the LEDs. This made it easier to understand what each part of the program was responsible for.

Using a state machine also helped make the behavior adaptable. Instead of hard-coding the entire sequence as one continuous operation, the program could transition between states representing different parts of the Morse code transmission. This makes the overall design easier to modify if additional messages or behaviors need to be added.

I also used descriptive variables and separated hardware initialization from the main program logic where possible. These practices make the code easier to read and provide a better foundation for modifying the project later.

## Conclusion

CS 350 gave me practical experience with emerging systems architectures by requiring me to connect software with physical hardware. The projects taught me that programming for an embedded system requires consideration of timing, hardware constraints, input and output devices, and system reliability in addition to normal programming concerns.

The experience I gained debugging the Raspberry Pi projects was particularly valuable because it required me to approach problems from both the software and hardware sides. These skills will be useful in future computer science courses and in my goal of working in software and game development.
