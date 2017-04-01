<h4>Windows Development</h4>
<p>Download and install latest version of <a href="https://cmake.org/download/">Cmake</a> and <a href="https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx">Visual Studio</a></p>
<h5>To get started:</h5>
 <ul>
 <li>Set up vcpkg: <a href="https://github.com/Microsoft/vcpkg">https://github.com/Microsoft/vcpkg</a></li>
 <li>Install dependencies</li>
</ul>
    
    C:\vcpkg> vcpkg install fltk:x86-windows-static boost:x86-windows-static openssl:x86-windows-static libjpeg-turbo:x86-windows-static zlib:x86-windows-static libuv:x86-windows-static

<p>Create a folder called build in the root of the source, then call cmake as below </p>

    C:\remote_access_library> mkdir build
    C:\remote_access_library> cd build
    C:\remote_access_library\build> cmake .. "-DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake"

<h4>Note: make sure to pass the <a href="https://github.com/Microsoft/vcpkg/blob/master/docs/EXAMPLES.md#example-1-2-b">CMAKE_TOOLCHAIN_FILE</a> when building to ensure the dependent libraries are linked in similar to below.</h4>