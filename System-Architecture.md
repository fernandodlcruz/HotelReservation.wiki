![Architecture](https://eunocontrole.com/wp-content/uploads/2019/02/System-Layers.png)

All layers can only access its descendant. The only exception is the Model layer that can be accessed by all layers

**Rest Layer**

This layer will expose our system as an RESTFul API

**Resource Layer**

Responsible for exposing each entity's methods as a Path for the API in the REST verbs

**Service Layer**

Layer responsible to hold the business logics of the system

**Repository Layer**

Layer where is stored all communication with the database

**MySql Database**

Storage of the system data