Using a graphical debugger can be extremely useful for understanding a codebase. There are many debuggers and many ways to use them with any given codebase. We have figured out how to use QTCreator to work with `dvmdostem` in a debugging context. QTCreator is a full-fledged IDE (Integrated Development Environment), and we will only be using a very small handful of the features available. An IDE is generally designed to manage all aspects of a development process, for example editing files, managing digital assets, building the code, debugging and even packaging software for shipment. We are basically using only the debugging and text editing features of QTCreator at this time.


1. Download and install QTCreator.
2. Open QTCreator
3. It may help to setup the sub-windows within QTCreator. I (Tobey) find it most useful to have the following panes open in the sidebar: 
 - Filesystem
 - Open Documents
 [[images/qtcreator-overview.png]]
4. Use the Filesystem sidebar to open the TEM.cpp file.
5. Make sure you have recently compiled the model (with `scons` or `make`) - we are *not* using QTCreators build system!
6. Click in the gutter to set a breakpoint.
 [[images/qtcreator-breakpoint.png]]
7. From the debug menu, choose "Start Debugging" > "Start and Debug External Application"
 [[images/qtcreator-start-debugging1.png]]

8. Fill out the options - path to your (compiled) executable, command line options, etc.
 [[images/qtcreator-start-debugging2.png]]

  > NOTE: With my version of QTCreator, I tend to have problems if I select "break at main", or if I set breakpoints too early in the application. Everything seems to work fine if I set my first breakpoint after the `BOOST_LOG_SEV(glg, note) << "Start dvmdostem @ " << ctime(&stime);` line (~TEM.cpp:173).

9. Use the debugger.
 [[images/qtcreator-using-the-debugger.png]]


For calibration:
Qtcreator Tools->Options->Debugger->Additional Startup Commands (or Debugging Helper Customization). Add ‘handle SIGINT pass’ (no quotes). When the program runs, use Ctrl-c in the terminal window as normal. It will stop and display variable contents in the debugger window, but not the ddt control menu. Hit continue, and the menu will display.