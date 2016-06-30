<h4>CodeLite setup</h4>
<h5>Dependencies:</h5>
<h4>libjpeg-turbo, Boost, Openssl, Fltk, HomeBrew(Package Manager like apt-get for Mac), and CodeLite</h4>

<ul>
<li>1) Install Codelite by going here: <a href="http://downloads.codelite.org">http://downloads.codelite.org</a></li>
<li>2) Install Homebrew by opening a terminal and typing:<br/>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"</li>
<li>3) Install Library Dependencies by opening a terminal and type:</li>
<li>brew install boost fltk libjpeg-turbo openssl</li>
</ul>
<h3>Building</h3>
<p>Download the latest code <a href="https://github.com/smasherprog/Remote_Access_Library/releases">Release</a> and extract anywhere</p>
<p>There are two solutions to open using codelite:</p>
<ul>
<li>
<b>Desktop_Server.workspace:</b> Builds an application you would give to a person and tell them to run so you can connect to their computer.
</li>
<li><b>Desktop_Client.workspace:</b> Builds an application you would use to connect to the Server application.</li>
</ul>
<h3>Mac Issues:</h3>
1)<br/>
You must also goto Settings -> Build Settings -> Compilers -> -> Advanced
and Uncheck the option: "Pass object list to the linker via file" to fix building otherwise nothing will build.
![](https://cloud.githubusercontent.com/assets/3393733/16475334/6db55476-3e32-11e6-919e-559974ef7836.PNG)
2)<br/>
You must turn off Smart Dashes otherwise your double dashes turn into a single dash which is NOT correct.
![](https://cloud.githubusercontent.com/assets/3393733/16475980/b5fc8d9e-3e37-11e6-8fa3-8c3e8a904501.PNG)
![](https://cloud.githubusercontent.com/assets/3393733/16475981/b5fcaea0-3e37-11e6-9657-22e4f89638df.PNG)
![](https://cloud.githubusercontent.com/assets/3393733/16475979/b5fbe646-3e37-11e6-9d09-f0b9c9fca37d.PNG)
![](https://cloud.githubusercontent.com/assets/3393733/16475982/b5fd9b94-3e37-11e6-9394-997fe9db30e2.PNG)
