<h4>CodeLite setup</h4>
<h5>Dependencies:</h5>
<h4>libjpeg-turbo, Boost, Openssl, Fltk, HomeBrew(Package Manager like apt-get for Mac), and CodeLite</h4>

<ul>
<li>1) Install Codelite by going here: <a href="http://downloads.codelite.org">http://downloads.codelite.org</a></li>
<li>2) Install Homebrew by opening a terminal and typing:</li>
<li>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"</li>
<li>3) Install Library Dependencies by opening a terminal and type:</li>
<li>brew install boost fltk libjpeg-turbo openssl</li>
<li>4) Setup file and folder links by opening a terminal and type:</li>
<li>cd /usr/local/include</li>
<li>ln -s ../opt/openssl/include/openssl .</li>
<li>ln -s ../opt/jpeg-turbo/include/turbojpeg.h .</li>
</ul>