<h4>Windows Development</h4>
<p>Download and install latest version of <a href="https://cmake.org/download/">Cmake/</a> and <a href="https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx">Visual Studio</a></p>
<h5>There are two ways to get started:</h5>
<hr/>
<h5>Simple:</h5>
<p>Run  <a href="https://github.com/smasherprog/Remote_Access_Library/blob/master/windows_build.bat">windows_build.bat</a>. This will create the visual studio files in the build\rat.sln</p>
<p>This will download and build all packages necessary and takes 10-15 minutes to build them.</p>
<hr/>
<h5>Standard:</h5>
 <h5>libjpeg-turbo, Boost, Openssl, Fltk, zlib</h5>
 <ul>
 <li>Set up vcpkg: <a href="https://github.com/Microsoft/vcpkg">https://github.com/Microsoft/vcpkg</a></li>
 <li>Install dependencies</li>
</ul>
    
    C:\vcpkg> vcpkg install fltk boost openssl libjpeg-turbo zlib


<h3>Building</h3>
<p>Download the latest code <a href="https://github.com/smasherprog/Remote_Access_Library/releases">Release</a> and extract anywhere and use cmake to build</p>
<h4>Note: make sure to pass the <a href="https://github.com/Microsoft/vcpkg/blob/master/docs/EXAMPLES.md#example-1-2-b">CMAKE_TOOLCHAIN_FILE</a> when building to ensure the dependent libraries are linked in similar to below.</h4>

    C:\remote_access_library> mkdir build
    C:\remote_access_library> cd build
    C:\remote_access_library\build> cmake .. "-DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake"

