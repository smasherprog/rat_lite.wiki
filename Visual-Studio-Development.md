<h4>Visual Studio 2015 setup</h4>
<h5>Dependencies:</h5>
<h4>Openssl</h4>
<ul>
<li>Download and install the latest release from <a href="https://slproweb.com/products/Win32OpenSSL.html">https://slproweb.com/products/Win32OpenSSL.html</a> . Don't download the light version, you need the other, regular version.</li>
<li>Install using the <b>defaults</b> and choose to install the binaries to the System directory, which means the install directories will be C:\OpenSSL-Win32 and C:\OpenSSL-Win64</li>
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