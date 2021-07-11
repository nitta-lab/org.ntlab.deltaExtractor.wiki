Delta extractor that is available on a trace-based debugger. The trace-based debugger was developed as an Eclipse plug-in that extends [our trace analysis platform](https://github.com/nitta-lab/org.ntlab.traceAnalysisPlatform). The debugger can read a trace file collected by our trace analysis platform and provides a debugger-like UI that allow the user to traverse the trace in the forward/reverse direction of the program execution.

***
# Getting Started
1. Installing the Eclipse platform<br>
Since this implementation of delta extractor is as an Eclipse plug-in, first, the Eclipse platform is needed on your machine.
2. Downloading two plug-ins<br>
Since the delta extractor plug-in was developed by extending our trace analysis platform plug-in, both plug-ins are needed. <br>
The latest version of the delta extractor plug-in is available [here](https://github.com/nitta-lab/org.ntlab.traceAnalysisPlatform/releases).<br>
The latest version of the trace analysis platform plug-in is available [here](https://github.com/nitta-lab/org.ntlab.deltaExtractor/releases).
3. Installing the plug-ins<br>
Put the downloaded JAR files into %ECLIPSE_HOME/dropins/plugins folder.

***
# How to Use
1. Launch the Eclipse platform with the plug-ins.
2. Open the perspective `Trace Debugger (Forward)` or `Trace Debugger (Reverse)`.<br>
![perspectives](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/perspectives.jpg)<br>
3. Open a trace file collected by our trace analysis platform (see [Quick Guide](https://github.com/nitta-lab/org.ntlab.traceAnalysisPlatform/wiki/Trace-Analysis-Platform-Quick-Guide) to collect trace files).<br>
![open](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/open_trace_file.jpg)<br>
4. Import the breakpoints from the Eclipse's debugger.<br>
![import](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/import_breakpoints.jpg)<br>
5. Start Debugging.
![debug](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/start_debugging.jpg)<br>
6. The execution is suspended at a breakpoint and the execution point can be transferred step by step in the forward and reverse directions.
![control](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/debugging_control.jpg)<br>
7. Delta can be extracted from `Variable view` just before or after a field is updated or just before an object is added to a collection object.
![delta](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/extract_delta.jpg)<br>
8. The current execution point can be backed to the point where the current value of a field was stored or where an object get from a collection object was added to the collection object.<br>
![delta](https://github.com/nitta-lab/org.ntlab.deltaExtractor/wiki/images/back_to_value_stored.jpg)<br>
***