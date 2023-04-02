<img width="1117" alt="Screenshot 2023-04-01 at 11 10 45 PM" src="https://user-images.githubusercontent.com/8399235/229332705-7379499d-8c31-4af6-abb1-4c40d111fd91.png">

# Overview

The system is structured as an engine class surrounded by a series of system modules. Each module manages other data and classes that the engine does not know about. For example, the engine starts the RendererFrontend but has no knowledge of the RendererBackend which the frontend manages.

# Application

[StratusApplication.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusApplication.h)

This is an extension of the SystemModule interface. This is the main class for an application executable. If you look at the source code under Examples/ you will find that each example has 1 class that implements Application which defines the entry point for that example's executable.

The Application serves as the single point of contact between the engine and application space.

# Engine

[StratusEngine.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusEngine.h)

1) Initialize all system modules in the correct order
2) Run the main update loop
3) Shut down all system modules in the correct order

# GraphicsDriver

[StratusGraphicsDriver.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusGraphicsDriver.h)

# Window

[StratusWindow.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusWindow.h)

# InputManager

[StratusWindow.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusWindow.h)

# TaskSystem

[StratusTaskSystem.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusTaskSystem.h)

# RendererFrontend

[StratusRendererFrontend.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusRendererFrontend.h)

# ResourceManager

[StratusResourceManager.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusResourceManager.h)

# MaterialManager

[StratusMaterial.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusMaterial.h)

# EntityManager

[StratusEntityManager.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusEntityManager.h)

# Log

[StratusLog.h](https://github.com/KTStephano/StratusGFX/blob/master/Source/Engine/StratusLog.h)