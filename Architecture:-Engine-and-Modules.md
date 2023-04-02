<img width="1117" alt="Screenshot 2023-04-01 at 11 10 45 PM" src="https://user-images.githubusercontent.com/8399235/229332705-7379499d-8c31-4af6-abb1-4c40d111fd91.png">

# Application

This is an extension of the SystemModule interface. This is the main class for an application executable. If you look at the source code under Examples/ you will find that each example has 1 class that implements Application which defines the entry point for that example's executable.

# Engine

1) Initialize all system modules in the correct order
2) Run the main update loop
3) Shut down all system modules in the correct order