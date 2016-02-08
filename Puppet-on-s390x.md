### Installing Puppet on s390x (with web resources - no GEM) 

***For this guide you will need to have some understanding on how puppet works. 
And how to set up puppet (for example master-client situation.)***
--> See: [https://puppetlabs.com/presentations/getting-started-puppet](https://puppetlabs.com/presentations/getting-started-puppet)

This how to will cover the installation of RUBY, Puppet, Hiera and Facter. It won't cover on how to set up puppet in a server-client env. This how to is tested on RHEL6 and RHEL7. 

### 1) Ruby  (version 2.2.2) 
Get the latest ruby version: [http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz](http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz)   
Or: `$ wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz`

Then unpack, configure, make and install the package.   
`$ tar -xvf ruby-2.2.2.tar.gz`   
`$ cd ruby-2.2.2    `   
`$ ./configure    `   
`$ make    `   
`$ make install`   
    

### 2) Puppet 



