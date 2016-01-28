<h4>Visual Studio 2015 setup</h4>
<h5>Dependencies:</h5>

<b>wxWidgets</b>

<ul>
<li>
Download the latest release from here https://github.com/wxWidgets/wxWidgets/releases. Currently working with 3.0.2
</li>
<li>
Extract to c:\wxWidgets
</li>
<li>
Open the latest solution file in C:\wxWidgets\build\msw\    as of 3.0.2  the solution is wx_vc12.sln
<br/>
</li>
<li>
Build all of the --x86 or x64, NOT BOTH!-- libraries in Visual studio by going to Build -> Batch Build -> Select All -> Build . . . .  This will take a long time (5-10 minutes) while the build performs. Dont build both 32 bit and 64 bit as one will overwrite the other.
</li>
</ul>
<p>If you attempt to build 3.0.2 and receive a the build error<br/>
<b>C1189 #error: Macro definition of snprintf conflicts with Standard Library function declaration</b><br/>
The fix is to open the file c:\wxwidgets\src\tiff\libtiff\tif_config.h, goto line 367 and replace it with the following
</p>

    #if (defined(_MSC_VER) && (_MSC_VER < 1900))
        #define snprintf _snprintf
    #endif
<p>Now, batch build and the compile will succeed.</p>
<p>Note on wxwidget batch build for 32/64 bit: The wxwidgets build process only supports either 64 bit or 32 bit at a time. Building one, then the other will overwrite the previous files because the Paths and names are the same.</p>
<h4>Boost</h4>
<ul>
<li>
Download the latest release from here http://sourceforge.net/projects/boost/files/boost-binaries/ Currently working with 1.60. For example, goto 1.60.0 folder, then download boost_1_60_0-msvc-14.0-64.exe and boost_1_60_0-msvc-14.0-32.exe
</li>
<li>Install to c:\boost</li>
</ul>
<h4>Openssl</h4>
<ul>
<li>Download and install the pre built openssl binaries for both 32 bit and 64 bit from https://slproweb.com/products/Win32OpenSSL.html. Don't download the light version, you need the other, regular version.</li>
<li>Install using the default installation directories, and choose to install the binaries to the /bin directory, not the system directory.</li>
</ul>
<h3>Building</h3>
<p>Download the latest code <a href="https://github.com/smasherprog/Remote_Access_Library/archive/master.zip">master.zip</a> and extract anywhere</p>
<p>There are two solutions:</p>
<ul>
<li>
<b>Server.sln:</b> Builds an application you would give to a person and tell them to run so you can connect to their computer.
</li>
<li><b>Client.sln:</b> Builds an application that you use to see and interact with the Server application.</li>
</ul>