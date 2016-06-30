<h4>CodeLite setup</h4>
<h5>Dependencies:</h5>
<h4>libjpeg-turbo, Boost, Openssl, Fltk, HomeBrew(Package Manager like apt-get for Mac), and CodeLite</h4>

<ul>
<li>1) Install Codelite by going here: <a href="http://downloads.codelite.org">http://downloads.codelite.org</a></li>
<li>2) Install Homebrew by opening a terminal and typing:<br/>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"</li>
<li>3) Install Library Dependencies by opening a terminal and type:</li>
<li>brew install boost fltk libjpeg-turbo openssl</li>
</ul>
You must also goto Settings -> Build Settings -> Compilers -> -> Advanced
and Uncheck the option: "Pass object list to the linker via file" to fix building.
![](https://cloud.githubusercontent.com/assets/3393733/16475334/6db55476-3e32-11e6-919e-559974ef7836.PNG)