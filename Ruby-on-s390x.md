### Installing Ruby (version 2.2.2) on s390X  
Get the latest ruby version: [http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz](http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz)   
Or: `$ wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.gz`

Then unpack, configure, make and install the package.   
`$ tar -xvf ruby-2.2.2.tar.gz`   
`$ cd ruby-2.2.2    `   
`$ ./configure    `   
`$ make    `   
`$ make install`   
  
After this run:  `$ ruby --version`  this should output something like this:  
`ruby 2.2.2p95 (2015-04-13 revision 50295) [s390x-linux]` 

###Common problems and fixes:  
**1) OpenSSL issues**  
Ruby and Puppet require Ruby to have access to openSSL, so make sure this is installed on your platform.  
To test openSSL support on Ruby execute: `$ /usr/bin/env ruby -e 'require "openssl"'`  
This should return nothing, if it returns something like this:  
`/usr/local/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in 'require': cannot load such file -- openssl (LoadError)
        from /usr/local/lib/ruby/2.2.0/rubygems/core_ext/kernel_require.rb:54:in 'require'
        from -e:1:in '<main>'`  
Do the following:  
  
1) Make sure these packages are installed: **gcc bzip2 openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel**   
2) Execute:  (Make sure you are in the same ruby directory as when you installed) 
`$ make clean`  
`$ ./configure` 
`$ make`  
`$ make install`  
3) Test again with: `$ /usr/bin/env ruby -e 'require "openssl"'`