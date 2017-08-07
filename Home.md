PUPPET
=======

Client/Server communication is via https (port 8140)

HOSTS Involved:
===============

Enter this entry on both cliient and master:--

cat /etc/hosts

192.168.122.20		masterxl6.example.com
192.168.122.21		node1xl6.example.com


Installing Puppet:
=================


For puppet rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-6.noarch.rpm

MASTER:
=======
yum install puppet-server
/etc/init.d/puppetmaster start
puppet --version
puppet resource package puppet ensure=latest
chkconfig puppetmaster on
puppet cert list

CLIENT:
======
#yum install puppet
#/etc/init.d/puppet start
#chkconfig puppet on

On agent configure:

[root@node1 tmp]# cat /etc/sysconfig/puppet
PUPPET_SERVER=puppetmaster.example.com

[root@node1 tmp]# cat /etc/puppet/puppet.conf
[agent]
    server=puppetmaster.example.com

Now you can start your Puppet client:
# service puppet start

We need to force our client to check in with the Puppet master by using:
# puppet agent --test

You should see something like the following output. Don't panic, this is desired as the server is still not verified on the Puppet master server.

Exiting; no certificate found and waitforcert is disabled


MASTER:
=======
Go back to your puppet master server and check certificate verification requests:
[root@masterxl6 ~]# puppet cert list
  "node1xl6.example.com" (SHA256) E4:5D:9C:5E:3D:3E:9C:F9:98:17:C8:86:55:A0:B8:1A:25:F1:0B:64:FC:31:5B:FE:7A:30:31:B2:1D:8D:C1:0D

[root@masterxl6 ~]# puppet cert sign node1xl6.example.com
Notice: Signed certificate request for node1xl6.example.com
Notice: Removing file Puppet::SSL::CertificateRequest node1xl6.example.com at '/var/lib/puppet/ssl/ca/requests/node1xl6.example.com.pem'

CREATE MANIFEST:

/etc/puppet/manifests/site.pp and run below command in the client node

CLIENT:
=======
#puppet agent -t

=================================================================================
More Commands:
=============

find out where the master manifest file is located:

[root@puppetmaster manifests]# puppet master --configprint manifest

/etc/puppet/manifests/site.pp


To get an overview of all available settings and their values, use the following command:

root@puppetmaster# puppet master --configprint all | less


================================

Manifest:
========
Reference Links:

https://docs.puppet.com/puppet/latest/type.html#user-attribute-shell

http://www.example42.com/tutorials/PuppetTutorial/#slide-0

1. Install a package:

package{ 'packagename':
	ensure => 'installed',
	ensure => 'running',
	}

class webtools{
	package { 'httpd':
	ensure =>'running',
	}
}




class local_repo{
	yumrepo { 'local-repo':
	enabled => 1,
	descr	=> 'Local repo',
	baseurl => 'file:///mnt',
	gpgcheck => 0,
	}
	}



class hostentries{
	host {'masterxl6.example.com':
	ensure => 'present',
	target => '/etc/hosts',
	ip	=> '192.168.122.20',
	hostaliases => ['masterx16.example.com','masterxl6'],
	}
	}	





