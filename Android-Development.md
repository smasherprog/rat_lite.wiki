<h4>Android setup</h4>
<p>All Android development is inside of Visual studio.</p>
<h3>Note: Visual Studio's android emulator has a bug which doesnt capture the screen properly -- its black. Also, thread switching does not work properly as well. So, use a physical device for android development.</h3>
<h5>Dependencies:</h5>
<p>All dependencies are in nuget packages, which are: boost; asio; open_ssl; libjpeg-turbo.</p>
<h3>Building</h3>
<p>Download the latest code <a href="https://github.com/smasherprog/Remote_Access_Library/archive/master.zip">master.zip</a> and extract anywhere</p>
<p>There currently one Solution:</p>
<ul>
<li>
<b>Mobile_Server.sln:</b> Builds an application you would give to a person and tell them to run so you can connect to their Android Device.
</li>