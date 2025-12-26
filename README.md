# sql_lite_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

singleton Pattern:
   Singleton pattern ensures a class has exactly one instance throughout the application lifecycle while providing global access to it. This creational design pattern restricts direct instantiation through private constructors, forcing use of a static getter or factory method. 

   Key Components
	•	Private constructor: Prevents external object creation ( DatabaseService._constructor() ).
	•	Static instance field: Holds the single object, often lazy-initialized.
	•	Static accessor:  get instance  returns the shared instance safely. 
