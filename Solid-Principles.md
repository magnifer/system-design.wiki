**SOLID PRINCIPLES**
***
### Single Responsibility Principle (SRP)
> SRP suggests that there should never be more than one reason for a class to change. In other words, every class should have only one responsibility.

### Open/Close Principle (OCP)
> OCP suggests that a class should be open for extension but closed for modification. This means that you can add new functionality without altering existing code.

### Liskov Substitution Principle (LSP)
> The LSP states that objects of a superclass should be able to replace objects of a subclass without affecting the correctness of the program.

### Interface Segregation Principle (ISP) 
> The ISP recommends that a class should not be forced to implement interfaces it does not use. It promotes the creation of smaller, more specific interfaces.

### Dependency Inversion Principle (DIP)
> The DIP emphasizes that high-level modules should not depend on low-level modules, but both should depend on abstractions. It also introduces the concept that abstractions should not depend on details, but details should depend on abstractions.

***

Lets Implement Solid Principles with Snake & Ladder game example.
***
We start with [NON SOLID APPROACH](https://github.com/magnifer/system-design/blob/main/solid_principles/00-non_solid_approach/non_solid_approach.cpp) and discuss the problems with this code:
  * The entire game logic — dice rolling, player movement, snake/ladder detection, and win condition — is implemented in a single main() function & is tightly coupled code.
  * Everything is procedural, with no clear responsibility separation or abstraction.
  * Open-Closed Principle Violation: To change rules (e.g., add more players), you'd have to modify main() directly, risking regressions.
  * No Reusability: No modular functions or classes. Can't reuse the dice logic or board elsewhere.
  * Difficult to Extend: 
    * Want multiplayer? Change a lot. 
    * Want logging or a GUI? Rewrite everything

***
Lets implement SRP [SINGLE RESPONSIBILITY PRINCIPLE](https://github.com/magnifer/system-design/blob/main/solid_principles/01-single_responsibility_principle/single_responsibility_principle.cpp)
* Move each responsibility to its own class/module:
  * Dice
  * Player
  * Board
  * Game Controller
* Since each class now has a clearly defined responsibility, the codebase becomes:
  * structured, readability and reusability is improved.
  * Easier to test and debug, as each module can be verified in isolation.
  * Simpler to modify, because changes in one functionality are localized and less likely to affect unrelated components.

***
Moving on to OCP [OPEN CLOSE PRINCIPLE](https://github.com/magnifer/system-design/blob/main/solid_principles/02-open_close_principle/open_close_principle.cpp)
* Now, if we want to implement new functionalities:
  * Add new board mechanism
  * Add more features to our board
  * use different dice behaviour, we have to modify existing classes.
* What should we do?
  * Create a dice interface IDice. Benefits? we can extend how dice behaves without modifying Game.
  * Introduce concept like IBoardRule: we can add snake, ladder and new elements which modify position without changing board class. 
***



