The images found in [https://ktstephano.github.io/rendering/stratusgfx/feature_reel](https://ktstephano.github.io/rendering/stratusgfx/feature_reel) and the video demo found at [https://www.youtube.com/watch?v=s5aIsgzwNPE](https://www.youtube.com/watch?v=s5aIsgzwNPE) were both created using the example code found under the Examples/ folder.

Each example is effectively its own project which implements the Application interface, defines the application entry point, and links against libStratusEngine. Here is the simplest possible example application:

    #include "StratusEngine.h"
    #include "StratusLog.h"

    // Create ExampleApp which implements the Application interface
    class ExampleApp : public stratus::Application {
    public:
        virtual ~ExampleApp() = default;

        const char * GetAppName() const override {
            // ExampleApp00 will show up as the name of the window
            return "ExampleApp00";
        }

        // Core engine design: by the time this function is called,
        // the application can safely use anything within the engine
        // without wondering if it has been initialized or not
        virtual bool Initialize() override {
            return true; // success
        }

        virtual stratus::SystemStatus Update(const double deltaSeconds) override {
            STRATUS_LOG 
                << "Successfully entered ExampleApp::Update! Delta seconds = " 
                << deltaSeconds 
                << std::endl;
            
            // Tells the engine to end after this frame
            return stratus::SystemStatus::SYSTEM_SHUTDOWN;
        }

        // Core engine design: this needs to be called first during shutdown 
        // so that any engine code the application calls won't crash
        virtual void Shutdown() override {
            STRATUS_LOG << "Successfully entered ExampleApp::ShutDown()" 
                        << std::endl;
        }
    };

    // Sets up the main loop and starts the engine
    // with a focus on ExampleApp class
    STRATUS_ENTRY_POINT(ExampleApp)

STRATUS_ENTRY_POINT defines the ExampleApp class as the main application and creates the main function which has a call to start the engine.

The source for the above example can be found under [Examples/ExampleEnv00/ExampleApp.cpp](https://github.com/KTStephano/StratusGFX/blob/master/Examples/ExampleEnv00/ExampleApp.cpp).