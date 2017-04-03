<h4>Mac Development</h4>
<p>Download and install latest version of Cmake following directions <a href="http://tudat.tudelft.nl/projects/tudat/wiki/Install_on_Mac_OS_X#Install-CMake-on-Mac-OS-X">here</a>. Cmake must be added to the PATH so cmake works via the comand line.</p>
<p>Xcode must be updated to the latest version.</p>

    xcode-select --install

<p>Install homebrew</p>

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" </dev/null

<p>Install dependencies</p>

    brew install fltk boost openssl libjpeg-turbo libuv

<p>Build with cmake</p>

    cmake -G Xcode -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl/ ..