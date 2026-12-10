# MSP Tech Club – ASU | Game Committee
## Session 5: Intro to SFML (C++ Game Basics)

---

## Table of Contents

1. [Random Numbers](#1-random-numbers)
2. [What is SFML?](#2-what-is-sfml)
3. [The Window](#3-the-window)
4. [The Game Loop](#4-the-game-loop)
5. [Shapes](#5-shapes)
   - [Circle](#51-circle)
   - [Rectangle](#52-rectangle)
   - [Scale](#53-scale)
   - [Origin](#54-origin)
   - [Position](#55-position)
6. [Events (User Input)](#6-events-user-input)
7. [Movement](#7-movement)
8. [Hands-On Task](#8-hands-on-task)
9. [Quick Cheat Sheet](#9-quick-cheat-sheet)

---

## 1. Random Numbers

Many things in a game can be random: item locations, speeds, number of enemies, etc.
The simplest way to get random numbers in C++ is the `rand()` function.

### Steps

1. Include `<cstdlib>` (for `rand()` and `srand()`)
2. Include `<ctime>` (for `time()`)
3. Set the random seed using `srand`
4. Generate a number using `rand`

```cpp
#include <cstdlib>   // for rand() and srand()
#include <ctime>     // for time(), makes numbers different each run

srand(time(0));      // seed the generator with the current time

int randomNumber = rand() % 100 + 1;
// rand()  -> generates a random number
// % 100   -> keeps it between 0 and 99
// + 1     -> shifts it to between 1 and 100
```

### What is a seed?

`srand` takes a **seed**. The seed decides which sequence of "random" numbers you get.

| Code | Result |
|------|--------|
| `srand(0);` | **Same** number sequence every run |
| `srand(time(0));` | **Different** number sequence every run |

> **Tip:** Call `srand(time(0))` **once**, at the start of `main()`, not inside a loop.

### Formula for any range

```cpp
int number = rand() % (max - min + 1) + min;   // number between min and max (inclusive)
```

### Practice: random number between 8 and 88

```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main()
{
    srand(time(0));
    int randomNumber = rand() % 81 + 8;   // 88 - 8 + 1 = 81 values, starting at 8

    cout << randomNumber;
}
```

> **Note:** The slide's answer uses `rand() % 80 + 9`, which gives 9 to 88. Using the formula above (`% 81 + 8`) gives the full range of 8 to 88.

---

## 2. What is SFML?

**SFML** = **S**imple and **F**ast **M**ultimedia **L**ibrary.

It gives you an easy interface for:

- System
- Window
- 2D Graphics
- Audio
- Networking

**Why use it?**

- **Multi-media:** five modules (system, window, graphics, audio, network)
- **Multi-platform:** Windows, Linux, macOS, Android and iOS (with limitations)
- **Multi-language:** official C and .NET bindings, plus Java, Ruby, Python, Go and more from the community

**Official website and tutorials:** [sfml-dev.org](https://www.sfml-dev.org)

---

## 3. The Window

The window is the screen that **displays** our items and graphics and **handles** inputs and events.

### Creating a window

```cpp
#include <SFML/Graphics.hpp>
using namespace sf;

int main()
{
    int windowWidth = 800;
    int windowHeight = 600;

    RenderWindow window(VideoMode(windowWidth, windowHeight), "SFML Window");

    return 0;
}
```

### SFML coordinate system

This is **very important**, especially for movement!

| Part | Description |
|------|-------------|
| Origin `(0, 0)` | The **top-left** corner of the window |
| x-axis | Positive going **right** |
| y-axis | Positive going **down** (not up!) |

```
(0,0) ------------> x
  |
  |
  |
  v
  y
```

### Window functions

| Function | What it does |
|----------|--------------|
| `isOpen()` | Returns `true` if the window is open, `false` otherwise |
| `close()` | Closes the window |
| `clear()` | Removes everything drawn in the window |
| `display()` | Shows what has been drawn on screen |
| `draw()` | Draws shapes and sprites (makes them visible) |

---

## 4. The Game Loop

The game loop is a **continuous, repeating cycle** (a `while` loop). It runs hundreds or thousands of times per second and is usually limited to **60 FPS**.

Every loop has three main phases:

```
Event  -->  Action  -->  Render
```

| Phase | Meaning |
|-------|---------|
| **Event** | Check what the user did (keys, mouse, closing the window) |
| **Action** | Update the game (move things, change colours, etc.) |
| **Render** | Clear the screen, draw everything, show it |

### Full template

```cpp
#include <iostream>
using namespace std;

#include <SFML/Graphics.hpp>
using namespace sf;

int main() {
    int windowWidth = 800, windowHeight = 600;
    RenderWindow window(VideoMode(windowWidth, windowHeight), "SFML Window");

    window.setFramerateLimit(60);          // lock at 60 FPS

    while (window.isOpen()) {              // GAME LOOP

        Event event;                       // EVENT & ACTION
        while (window.pollEvent(event)) {
            // handle events here
        }

        window.clear();                    // RENDER
        // window.draw(...);  <- draw your objects here
        window.display();
    }

    return 0;
}
```

> **Remember the order inside Render:** `clear()` then `draw()` then `display()`.

---

## 5. Shapes

### 5.1 Circle

```cpp
CircleShape circle1;                      // create
circle1.setRadius(100);                   // radius in pixels
circle1.setFillColor(Color::White);       // colour
```

Draw it inside the game loop:

```cpp
window.clear();
window.draw(circle1);
window.display();
```

#### Making other shapes with a circle

A `CircleShape` is really a polygon with many points. Change the number of points to get other shapes:

```cpp
CircleShape circle3(100), circle4(100), circle12(100);

circle3.setPointCount(3);     // triangle
circle4.setPointCount(4);     // square (shown as a diamond)
circle12.setPointCount(12);   // 12-sided shape (looks almost round)
```

Shortcut: create and set radius and points in one line:

```cpp
CircleShape circle(100, 12);   // (radius, number of points)
```

### 5.2 Rectangle

SFML uses `Vector2f` to store an `(x, y)` pair of decimal numbers.

```cpp
Vector2f vector;        // (x, y)
vector.x = 600;
vector.y = 300;

RectangleShape rectangle;           // size is (width, height)
rectangle.setSize(vector);
rectangle.setFillColor(Color::Red);
```

You can also write it in one line:

```cpp
RectangleShape rect(Vector2f(100, 50));   // width = 100, height = 50
```

### 5.3 Scale

Scale resizes a shape.

```cpp
shape.setScale(x, y);
```

| Scale value | Result |
|-------------|--------|
| `1` | Normal size (default) |
| Less than `1` (e.g. `0.5`) | Smaller |
| Greater than `1` (e.g. `2`) | Bigger |
| Negative (e.g. `-1`) | Mirrors (flips) the shape |

### 5.4 Origin

The **origin** is the point on the shape that SFML uses for **positioning, rotating and scaling**.

- **By default**, the origin is the **top-left corner** of the shape's bounding box, point `(0, 0)`.
- You can move it to any other point, for example the centre.

**Make the origin the exact centre:**

```cpp
RectangleShape rect(Vector2f(100, 50));
rect.setOrigin(rect.getSize().x / 2, rect.getSize().y / 2);
```

### 5.5 Position

| Function | What it does |
|----------|--------------|
| `setPosition(x, y)` | Puts the shape at a specific position in the window |
| `getPosition()` | Gets the shape's current position |

**Position depends on the origin!** The origin point is the part of the shape that lands on the position you set.

```cpp
// With the origin in the CENTRE:
RectangleShape rect(Vector2f(100, 50));
rect.setOrigin(rect.getSize().x / 2, rect.getSize().y / 2);
rect.setPosition(100, 150);     // the CENTRE of the rectangle is at (100, 150)

// With the DEFAULT origin (top-left):
RectangleShape rect2(Vector2f(100, 50));
rect2.setPosition(100, 150);    // the TOP-LEFT corner is at (100, 150)
```

---

## 6. Events (User Input)

SFML has a flexible event system for **user input** (keyboard, mouse) and **system events** (like closing the window).

### Basic event handling (closing the window)

```cpp
while (window.isOpen()) {
    Event event;                              // create an event

    while (window.pollEvent(event)) {         // check for events
        if (event.type == Event::Closed)
            window.close();
    }

    window.clear();
    window.display();
}
```

### Method 1: Inside `pollEvent()`

**Use for:** single inputs (one action per press).

| Device | Event types |
|--------|-------------|
| Keyboard | `KeyPressed`, `KeyReleased` |
| Mouse | `MouseButtonPressed`, `MouseButtonReleased` |

```cpp
while (window.pollEvent(event)) {
    if (event.type == Event::Closed)
        window.close();

    if (event.type == Event::KeyPressed) {
        if (event.key.code == Keyboard::Space)
            cout << "Space key pressed" << endl;
    }
}
```

### Method 2: Anywhere in the game loop

**Use for:** looping inputs (keep doing something while a key is held down).

| Device | Function |
|--------|----------|
| Keyboard | `Keyboard::isKeyPressed(Keyboard::...)` |
| Mouse | `Mouse::isButtonPressed(Mouse::...)` |

```cpp
if (Keyboard::isKeyPressed(Keyboard::Space))
    cout << "Space key pressed" << endl;
```

### Which method should I use?

| Situation | Method |
|-----------|--------|
| Happens **once** per key press (pause, change colour, shoot once) | Method 1 (`pollEvent`) |
| Happens **continuously** while held (walking, moving) | Method 2 (`isKeyPressed`) |

---

## 7. Movement

Use the `move(x, y)` function. It **adds** `x` and `y` to the shape's current position.

**Don't forget the SFML coordinates:** up is **negative** y, down is **positive** y.

```cpp
if (Keyboard::isKeyPressed(Keyboard::Up))
    circle.move(0, -1);     // up

if (Keyboard::isKeyPressed(Keyboard::Down))
    circle.move(0, 1);      // down

if (Keyboard::isKeyPressed(Keyboard::Left))
    circle.move(-1, 0);     // left

if (Keyboard::isKeyPressed(Keyboard::Right))
    circle.move(1, 0);      // right
```

| Direction | `move(x, y)` |
|-----------|--------------|
| Up | `move(0, -1)` |
| Down | `move(0, 1)` |
| Left | `move(-1, 0)` |
| Right | `move(1, 0)` |

> **Tip:** Change `1` to a bigger number (like `5`) to make the shape move faster.

---

## 8. Hands-On Task

**Make a window, create a blue circle, and handle 4 events:**

1. Close the window
2. If you press `ESC`, display "Pause"
3. Move the circle (arrow keys)
4. If you press `Space`, change the circle's colour to red

### Try it yourself first, then check the solution below

<details>
<summary>Click to see a sample solution</summary>

```cpp
#include <iostream>
using namespace std;

#include <SFML/Graphics.hpp>
using namespace sf;

int main() {
    RenderWindow window(VideoMode(800, 600), "Hands On");
    window.setFramerateLimit(60);

    CircleShape circle(50);
    circle.setFillColor(Color::Blue);
    circle.setPosition(375, 275);

    while (window.isOpen()) {

        // ---------- EVENTS (single inputs) ----------
        Event event;
        while (window.pollEvent(event)) {
            // 1. Close the window
            if (event.type == Event::Closed)
                window.close();

            if (event.type == Event::KeyPressed) {
                // 2. ESC -> display "Pause"
                if (event.key.code == Keyboard::Escape)
                    cout << "Pause" << endl;

                // 4. Space -> change colour to red
                if (event.key.code == Keyboard::Space)
                    circle.setFillColor(Color::Red);
            }
        }

        // ---------- ACTION (looping inputs) ----------
        // 3. Movement
        if (Keyboard::isKeyPressed(Keyboard::Up))
            circle.move(0, -3);
        if (Keyboard::isKeyPressed(Keyboard::Down))
            circle.move(0, 3);
        if (Keyboard::isKeyPressed(Keyboard::Left))
            circle.move(-3, 0);
        if (Keyboard::isKeyPressed(Keyboard::Right))
            circle.move(3, 0);

        // ---------- RENDER ----------
        window.clear();
        window.draw(circle);
        window.display();
    }

    return 0;
}
```

</details>

---

## 9. Quick Cheat Sheet

### Random

| Code | Purpose |
|------|---------|
| `srand(time(0));` | Seed the generator (once, at the start) |
| `rand() % (max - min + 1) + min` | Random number from `min` to `max` |

### Window

| Code | Purpose |
|------|---------|
| `RenderWindow window(VideoMode(w, h), "title");` | Create a window |
| `window.setFramerateLimit(60);` | Limit to 60 FPS |
| `window.isOpen()` | Is the window open? |
| `window.close()` | Close the window |
| `window.clear()` | Clear the screen |
| `window.draw(shape)` | Draw a shape |
| `window.display()` | Show the frame |

### Shapes

| Code | Purpose |
|------|---------|
| `CircleShape c(radius, points);` | Create a circle or polygon |
| `RectangleShape r(Vector2f(w, h));` | Create a rectangle |
| `setFillColor(Color::Red)` | Set colour |
| `setScale(x, y)` | Resize |
| `setOrigin(x, y)` | Change the reference point |
| `setPosition(x, y)` / `getPosition()` | Set / get position |
| `move(x, y)` | Move by an amount |

### Events

| Code | Purpose |
|------|---------|
| `window.pollEvent(event)` | Check for events |
| `event.type == Event::Closed` | Window close button pressed |
| `event.type == Event::KeyPressed` | A key was pressed (single) |
| `event.key.code == Keyboard::Space` | Which key was pressed |
| `Keyboard::isKeyPressed(Keyboard::Up)` | Is the key held down? |
| `Mouse::isButtonPressed(Mouse::Left)` | Is the mouse button held down? |

### Common mistakes to avoid

- Forgetting `window.clear()` / `window.draw()` / `window.display()` in the loop
- Thinking `y` goes **up**: in SFML, `y` goes **down**
- Using `isKeyPressed` for single actions (it will fire every frame while held)
- Forgetting to set the origin before positioning a shape you want centred
- Calling `srand(time(0))` inside the game loop

> **Version note:** These notes use the SFML 2.x style (`VideoMode(w, h)`, `Event event;`, `pollEvent(event)`). SFML 3 changed some of these (for example, `pollEvent()` now returns an optional event). If your code doesn't compile, check which version you installed.

---

*End of Session 5 – Game Committee, MSP Tech Club – ASU*
