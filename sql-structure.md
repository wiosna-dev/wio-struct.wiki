#wio-struct
Module should be capable to store multiple data about each node in organization structure.

##Multiple structure trees
We want to keep multiple structures in the same database ecosystem.   
Not all the must be independent.    
Some new structure trees could grow in the middle of old ones.    
Some structures can share some of the nodes.

##Real world administrative structure added
We have big needs to map structure of our organizations to the administrative structure of a country.   
Organization structures and administrative structure trees will be linked for easier search.

##Almost-tree structures
Our structures have the tree form. Or they so in 95% of cases. We want to treat them as trees but with possibility of making "hacks".   
Some trees can split and then join again few levels lower or be linked to other items on the same level.

We are using graph theory model where we have **nodes** and **links** that connecting them.   
Additionally we store **node_flags** as informations about regions. The informations can be different types as: is region claimed, by whom, is it working, is it sponsored, is it shown on different maps or lists etc.

We also have 3 valueObject-like tables.

### wio_struct_type
This is first valueObject-like table.    
It holds the names of structure networks in our system. It serves as reference to all other tables.    
0 network is administrative structure of real world.    
1-... networks are structures of our organizations.

```sql
CREATE TABLE `wio_struct_networks` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `name` VARCHAR(64) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

###who_struct_node_types
This is second valueObject-like table.   
Here we keep types of our nodes.    
Node types are network related.
Examples:
- Country - Administrative
- State - Administrative
- State - Organization 1
- Region - Administrative
- Region - Organization 2
- City - Administrative
- Area - Organization 1
- School - Administravice
- School-Collegium - Organization 2

Every node has one node_type

```sql
CREATE TABLE `wio_struct_node_types` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `struct_network_id` INT(11) NOT NULL ,
    `name` VARCHAR(64) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

###wio_struct_nodes
One of main tables in database.    
Here we hold tree nodes with some main informations about them.   
For now we keep name of the node with GoogleMaps lat-lng geographical informations.   
All informations that can easily change should be kept in **node_flags** table.  

```sql
CREATE TABLE `wio_struct_nodes` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_type_id` INT(11) NOT NULL ,
    `name` VARCHAR(64) NOT NULL ,
    `lat` FLOAT( 10, 6 ) NOT NULL ,
    `lng` FLOAT( 10, 6 ) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

```sql
CREATE TABLE `wio_struct_links` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_parent_id` INT(11) NOT NULL ,
    `node_children_id` INT(11) NOT NULL ,
    `link_type` INT(3) NOT NULL ,
    `generated_automaticly` INT(3) NOT NULL ,
    PRIMARY KEY (`id`)
);
```


```sql
CREATE TABLE `wio_struct_node_flags_types` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `name` VARCHAR(64) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

```sql
CREATE TABLE `wio_struct_node_flags` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_state_type_id` INT(11) NOT NULL ,
    `node_state_data` VARCHAR(255) NOT NULL ,
    PRIMARY KEY (`id`)
);
```
