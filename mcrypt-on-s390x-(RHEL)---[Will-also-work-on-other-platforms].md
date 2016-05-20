# mcrypt 

First of all get the latest version of libmcrypt: https://sourceforge.net/projects/mcrypt/files/Libmcrypt/ 
<br/>
Then check your version of PHP:   `php --version`
<br />
Go to the PHP museum and download your php source code (for your version) : http://museum.php.net/
<br />
Then download mhash (you need it as a dependency):  https://sourceforge.net/projects/mhash/ <br />
<br /><br />
### Time to install
You will need g++ to build this, just check with yum or:  `yum install gcc-c++`
<br />
Install libmcrypt: <br />
`./configure --disable-posix-threads --enable-static` <br />
`make` <br />
`make install` <br />
<br />
Install mhash: <br />
`./configure`<br />
`make`<br />
`make install`<br />
<br />
Then in the unzipped php directory go to:  ./ext/mcrypt/ <br />
The the following code:<br />
`phpize`<br />
`aclocal`<br />
`./configure`<br />
`make`<br />
`make install`<br />
`service httpd restart`<br />
<br />
Then verify with: `php --ini` to check if  mcrypt is available. 
