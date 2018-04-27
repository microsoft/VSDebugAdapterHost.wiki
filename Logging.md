The Visual Studio Debug Adapter Host supports a logging mechanism to allow inspection of all CDP messages passing to and from the debug adapter, as well as any errors or warnings produced by the Debug Adapter Host itself.

To enable logging:
1. Open the Visual Studio "Command" window by clicking the "View" menu, then "Other Windows", then "Command Window".
2. In the "Command" window, enter `DebugAdapterHost.Logging /On /OutputWindow`

This will direct all output from the Debug Adapter Host to a "Debug Adapter Host Log" pane in the "Output" window.  Logging to a file is also supported - enter `DebugAdapterHost.Logging` with no arguments to see a list of all options.
