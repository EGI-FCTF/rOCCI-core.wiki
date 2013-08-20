rOCCI-core
----------

## Basics

### Prerequisites
#### Debian-based distributions (apt/deb)
~~~
~~~
#### RHEL-based distributions (yum/RPM)
~~~
yum install -y ruby ruby-devel rubygems make gcc libxml2-devel libxslt-devel oniguruma-devel
~~~

### Installation
~~~
gem install rake
gem install occi-core
~~~

### Usage
~~~
require 'rubygems'
require 'occi-core'
~~~

## rOCCI-core parts
* OCCI classes
* OCCI parser
* OVF/OVA parser
* Logger
* Model
* Settings

## OCCI classes
### Core
~~~
Occi::Core.constants

=> [:Properties, :Attributes, :Category, :Categories, :Kind, :Kinds, :Mixin, :Mixins, :Dependencies, :Action, :ActionInstance, :Actions, :Entities, :Entity, :Link, :Links, :Resource, :Resources]
~~~

#### Category
##### Action
##### Kind
##### Mixin

#### Entity
##### Resource
##### Link

### Infrastucture
#### Compute
#### Network
#### Storage
#### OsTpl
#### ResourceTpl
#### NetworkInterface
#### StorageLink

### Collection

### Rendering
#### JSON (application/occi+json)
#### HTTP headers (text/occi)
#### HTTP body (text/plain)

## OCCI parser
### Supported content types
* text/plain (HTTP body)
* text/occi (HTTP headers)
* application/occi+json
* application/xml

### `.parse`
**Returns `Occi::Collection`**
~~~
# EACH HEADER MUST BE AN ARRAY!
#
#response.headers = {
#  'Location' => [
#    'http://localhost:3000/compute/1231314',
#    'http://localhost:3000/compute/1231314',
#    'http://localhost:3000/compute/1231314'
#  ]
#}

#entity_type = Occi::Core::Link
# or
#entity_type = Occi::Core::Resource

#request_path = 'http://localhost:3000/-/'
# or
#request_path = 'http://localhost:3000/compute/'
# etc.

collection = Occi::Parser.parse response.content_type, response.body, request_path.include?('-/'), entity_type, response.headers
~~~
~~~
compute_text_plain = %Q|Category: compute;scheme="http://schemas.ogf.org/occi/infrastructure#";class="kind"
Category: compute;scheme="http://opennebula.org/occi/infrastructure#";class="mixin"
X-OCCI-Attribute: occi.core.id="0953b280-28ac-5d77-abe7-5fb67118c01c"
X-OCCI-Attribute: occi.core.title="one-33064"
X-OCCI-Attribute: occi.compute.cores=1
X-OCCI-Attribute: occi.compute.memory=0.256
X-OCCI-Attribute: occi.compute.architecture="x86"
X-OCCI-Attribute: occi.compute.speed=1
X-OCCI-Attribute: occi.compute.state="active"
X-OCCI-Attribute: org.opennebula.compute.cpu=1.0
Link: </storage/e60aa2b8-0c86-5973-b93e-30c5c46d6eac>;rel="http://schemas.ogf.org/occi/infrastructure#storage";self="/storagelink/b2f7f1de-c60c-5b08-879c-81f52429c4ef";category="http://schemas.ogf.org/occi/infrastructure#storagelink";occi.core.id="b2f7f1de-c60c-5b08-879c-81f52429c4ef" occi.core.title="monitoring" occi.storagelink.deviceid="xvda" occi.storagelink.state="inactive" org.opennebula.storagelink.bus="ide" org.opennebula.storagelink.driver="tap2:tapdisk:aio:"
Link: </network/e4bd81c4-adda-5626-840d-39bb7959db97>;rel="http://schemas.ogf.org/occi/infrastructure#network";self="/networkinterface/e75ab249-9325-511c-82b8-a7e4430381e3";category="http://schemas.ogf.org/occi/infrastructure#networkinterface";occi.core.id="e75ab249-9325-511c-82b8-a7e4430381e3" occi.core.title="monitoring" occi.networkinterface.address="192.168.254.18" occi.networkinterface.mac="02:00:c0:a8:fe:12" occi.networkinterface.state="inactive" org.opennebula.networkinterface.bridge="xenbr0"
|

collection = Occi::Parser.parse 'text/plain', compute_text_plain, false, Occi::Core::Resource, {}
~~~

### `.locations`
**Returns `Array`**
~~~
# EACH HEADER MUST BE AN ARRAY!
#
#response.headers = {
#  'Location' => [
#    'http://localhost:3000/compute/1231314',
#    'http://localhost:3000/compute/1231314',
#    'http://localhost:3000/compute/1231314'
#  ]
#}

Occi::Parser.locations(response.content_type, response.body, response.headers)
~~~
~~~
locations_uri_list = %Q|http://localhost:3000/compute/1231314
http://localhost:3000/compute/1231314
http://localhost:3000/compute/1231314
|

Occi::Parser.locations('text/uri-list', locations_uri_list, {})
~~~

## OVF/OVA parser
### OVF
### OVA

## Logger
~~~
Occi::Log.new STDERR
Occi::Log.new STDOUT

logger = Occi::Log.new STDERR
logger.level = Occi::Log::DEBUG
logger.level = Occi::Log::INFO

Occi::Log.info "INFO message"
Occi::Log.debug "DEBUG message"
Occi::Log.warn "WARN message"
Occi::Log.error "ERROR message"
~~~

## Model
~~~
model_text_plain = %Q|Category: entity;scheme="http://schemas.ogf.org/occi/core#";class="kind";title="Entity";location="/entity/";attributes="occi.core.id occi.core.title"
Category: resource;scheme="http://schemas.ogf.org/occi/core#";class="kind";title="Resource";rel="http://schemas.ogf.org/occi/core#entity";location="/resource/";attributes="occi.core.summary"
Category: link;scheme="http://schemas.ogf.org/occi/core#";class="kind";title="Link";rel="http://schemas.ogf.org/occi/core#entity";location="/link/";attributes="occi.core.target occi.core.source"
Category: compute;scheme="http://schemas.ogf.org/occi/infrastructure#";class="kind";title="Compute Resource";rel="http://schemas.ogf.org/occi/core#resource";location="/compute/";attributes="occi.compute.architecture occi.compute.cores occi.compute.hostname occi.compute.speed occi.compute.memory occi.compute.state";actions="http://schemas.ogf.org/occi/infrastructure/compute/action#start http://schemas.ogf.org/occi/infrastructure/compute/action#stop http://schemas.ogf.org/occi/infrastructure/compute/action#restart http://schemas.ogf.org/occi/infrastructure/compute/action#suspend"
Category: small;scheme="http://occi.localhost:3000/occi/infrastructure/resource_tpl#";class="mixin";title="Small Instance";rel="http://schemas.ogf.org/occi/infrastructure#resource_tpl";location="/mixins/small/";attributes="occi.compute.architecture occi.compute.cores occi.compute.speed occi.compute.memory"
Category: monitoring;scheme="http://occi.localhost:3000/occi/infrastructure/os_tpl#";class="mixin";title="monitoring";rel="http://schemas.ogf.org/occi/infrastructure#os_tpl";location="/mixins/monitoring/"
Category: start;scheme="http://schemas.ogf.org/occi/infrastructure/compute/action#";class="action";title="Start Compute instance"
Category: stop;scheme="http://schemas.ogf.org/occi/infrastructure/compute/action#";class="action";title="Stop Compute instance";attributes="method"
|
model_collection = Occi::Parser.parse 'text/plain', model_text_plain, true

model = Occi::Model.new model_collection
~~~

## Settings