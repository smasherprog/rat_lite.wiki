<h4>CodeLite setup</h4>
<h5>Dependencies:</h5>
<h4>libjpeg-turbo, Boost, Openssl, Fltk, HomeBrew(Package Manager like apt-get for Mac), and CodeLite</h4>

<ul>
<li>Install Codelite by going here: <a href="http://downloads.codelite.org">http://downloads.codelite.org</a></li>
<li>Install Homebrew by opening a terminal and typing:</li>
</ul>
<p>
<b>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"</b></p>
<li>Install Library Dependencies by opening a terminal and type:</li>
<li>brew install boost fltk libjpeg-turbo openssl</li>
<li>Setup file and folder links by opening a terminal and type:</li>
<li>cd /usr/local/include</li>
<li>ln -s ../opt/openssl/include/openssl .</li>
</ul>