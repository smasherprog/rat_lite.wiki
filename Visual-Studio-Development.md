<h4>Visual Studio 2015 setup</h4>
<h5>Dependencies:</h5>
<h4>libjpeg-turbo</h4>
<ul>
<li>
Download the latest release from <a href="http://sourceforge.net/projects/libjpeg-turbo/files/">http://sourceforge.net/projects/libjpeg-turbo/files/</a> Currently working with 1.4.2. For example, goto 1.4.2 folder, then download and install libjpeg-turbo-1.4.2-vc64.exe and libjpeg-turbo-1.4.2-vc.exe
</li>
<li>Install using defaults, which means the install directories will be C:\libjpeg-turbo and C:\libjpeg-turbo-64</li>
</ul>
<h4>Boost</h4>
<ul>
<li>
Download the latest release from <a href="http://sourceforge.net/projects/boost/files/boost-binaries/">http://sourceforge.net/projects/boost/files/boost-binaries/</a> Currently working with 1.60. For example, goto 1.60.0 folder, then download boost_1_60_0-msvc-14.0-64.exe and boost_1_60_0-msvc-14.0-32.exe
</li>
<li>Install to c:\boost</li>
</ul>
<h4>Openssl</h4>
<ul>
<li>Download and install the pre built openssl binaries for both 32 bit and 64 bit from https://slproweb.com/products/Win32OpenSSL.html. Don't download the light version, you need the other, regular version.</li>
<li>Install using the default installation directories, and choose to install the binaries to the System directory, which means the install directories will be C:\OpenSSL-Win32 and C:\OpenSSL-Win64</li>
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