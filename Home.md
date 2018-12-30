### Running the code:

The github is structured so that the raw code is within the server and client folders. This is where the code was developed.

_`Server/Server.cpp`_\
_`Client/Client.cpp`_

When compiling and running the code **visual studio** should be used, therefore the visual studio project files are provided within the _**final**_ folder.

`Final/Client/Client.sln`\
`Final/Server/Server.sln`

To run these, open each project in visual studio and run using **Local Windows Debugger**. Alternatively you can just run the exe-files within the release folders of both the client and the server. The server should be run first, to prevent the client from timing out.

`Final/Client/Release/Client.exe`\
`Final/Server/Release/Server.exe`

**NOTICE:** The server and client must be run on the same computer since the client is trying to connect to localhost.

### Why Visual Studio?

The reason we are using Visual Studio for this project is that it was the only program which would compile the code correctly on all computers. With the pragma comment seemingly being the problem giving an error using most other compilers.  
We managed to find an alternative to the winsocket library: `#include <sys/socket.h>` But this turned out to work only on two of the group computers. One MacOS and one Windows.
