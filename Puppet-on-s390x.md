### Installing Puppet on s390x (with web resources - no GEM) 

***For this guide you will need to have some understanding on how puppet works. 
And how to set up puppet (for example master-client situation.)***
--> See: [https://puppetlabs.com/presentations/getting-started-puppet](https://puppetlabs.com/presentations/getting-started-puppet)

This how to will cover the installation of RUBY, Puppet, Hiera and Facter. It won't cover on how to set up puppet in a server-client env. This how to is tested on RHEL6 and RHEL7. 

### 1) Ruby  (version 2.2.2) 
[https://github.com/cr0ky/s390x/wiki/Ruby-on-s390x](https://github.com/cr0ky/s390x/wiki/Ruby-on-s390x)  
(Separate page since Ruby is used for more things) 

### 2) Installing facter (version 3.1.4) 
Puppet requires facter to be installed. (Collects facts from the clients more info: [https://puppetlabs.com/facter](https://puppetlabs.com/facter))  
Get the latest facter version here: [https://github.com/puppetlabs/facter/releases](https://github.com/puppetlabs/facter/releases) Or here: [https://downloads.puppetlabs.com/facter/](https://downloads.puppetlabs.com/facter/)
In order to make (cmake) facter, you will need cmake version 3.2.2 or higher. (if not check: [https://github.com/cr0ky/s390x/wiki/cmake-on-s390x](https://github.com/cr0ky/s390x/wiki/cmake-on-s390x) )  


  
### 3) Puppet (version 4.3.2) 
Get the versions source code: [https://github.com/puppetlabs/puppet/releases/tag/4.3.2] (https://github.com/puppetlabs/puppet/releases/tag/4.3.2 )  

`$ tar -xvf puppet-4.3.2.tar.gz` 
`$ cd puppet-4.3.2` 



