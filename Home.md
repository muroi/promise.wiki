# NFV Architecture Design

TBD

# features list
## Common functions
This section shows common functions that all of promise deployment uses. Each page has the overview and design architecture of the functions.

* [[Reservation]]
* [[List]]
* [[Association]]
* [[Finish]]

## Optional functions
This section shows optional functions that some of promise deployment/operator can use. You don't need to use this functions unless you want to use 

The list categorizes every option into CRUD regarding to every steps based on the operations.

### Create

#### Reservation step

* [[In Used Hypervisors]]: Choosing in-used Hypervisors for the aggregation or not
* [[Scheduling for Normal Flavors]]: Accepting VMs of normal flavors to be scheduled onto aggregated hypervisors
* [[One Reservation with Multi Flavors]]: Defining multiple flavors for one reservation
* [[Algorithms for Choosing Hypervisors]]: Using another non-greedy algorithm to choose hypervisors
* [[Multi AZ or Region]]: Accross multi-AZ/region of one reservation

### Update

#### Association step

* [[Reservation for Multi Tenants]]: Associating one reservation with multi tenants/VNF Managers
* [[How to Manage non reserved VM]]: Managing non-reserved VM on reserved hypervisors

#### During Reservation Time Window

* [[Usage in Reservation Window]]: Explicity of usage control of the reservation
* [[Change User]]: Changeing tenant/VNF Manager that using the reservation to another
* [[Change End Time]]: Extending or moving up the end time of a reservation

#### Anytime

* [[Flavor Size Change]]: Changing a flavor size of a reservation
* [[Amount of VM Change]]: Changing amount of a reservation

### Delete
#### Finish step

* [[Keeps VM Alive]]: Keeping VMs created as the reservation alive after end time