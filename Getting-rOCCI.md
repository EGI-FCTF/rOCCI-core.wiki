== Installing Prerequisites ==

Certain packages need to be present in your system for the gem and its dependences to be downloaded and built properly.

=== Debian-based distributions (apt/deb) ===

 apt-get install -y ruby ruby-devel rubygems make gcc

=== RHEL-based distributions (yum/RPM) ===

 yum install -y ruby ruby-devel rubygems make gcc libxml2-devel libxslt-devel oniguruma-devel


== Installation ==

gem install rake
gem install occi-core

== Usage ==

require 'occi-core'

