# Activity 2: Easy Creation of a New Route (Navigation)

**Author:** HYNDI ELMEHDI

## Project Overview

This project is a Flutter application designed to demonstrate multi-screen navigation using the Flutter Navigator API. It showcases how to declare different widgets as routes and transition between them with page routes, passing execution control and user focus back and forth.

## Application Architecture

The application is structured using a simple, widget-driven architecture where screens represent distinct UI configurations (routes) rendered dynamically.

1. **Application Shell (MyApp):**
   The main class defines the root widget of the application. It configures the MaterialApp, establishes the global color scheme (Material 3 Dark Theme with a green accent), defines basic styles for the interactive elements (elevated buttons), and declares the entry screen (FirstRoute) of the application.

2. **First Screen (FirstRoute):**
   This represents the entry route of the user flow. It is a stateless widget that builds a standard scaffold containing an AppBar and a centered ElevatedButton. When the button is activated, the presentation layer pushes a new route onto the navigation stack.

3. **Second Screen (SecondRoute):**
   This represents the secondary route. It is a stateless widget that builds a scaffold with its own AppBar and an ElevatedButton. When activated, the presentation layer pops the route off the navigation stack, returning the view to the preceding screen.

## Application Workflow

1. **App Bootstrapping:**
   When the Flutter app is run, the main function executes the MaterialApp, which renders the FirstRoute as the starting route on the screen.

2. **Transitioning Forward (Push):**
   When the user clicks the "Open route" button on the first screen, the onPressed handler calls Navigator.push. This method requires a BuildContext and a Route object (instantiated here as a MaterialPageRoute containing the SecondRoute widget). The Navigator pushes the SecondRoute onto the application's history stack, which transitions the display from the first screen to the second screen.

3. **Transitioning Backward (Pop):**
   When the user clicks the "Go back!" button on the second screen, the onPressed handler calls Navigator.pop with the current BuildContext. This instruction removes (pops) the top-most route (SecondRoute) from the history stack, automatically returning the user's view and focus back to the FirstRoute.

## Snapshots

### First Route
![First Route](snapshots/first-route.png)

### Second Route
![Second Route](snapshots/second-route.png)
