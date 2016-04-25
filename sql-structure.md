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


```sql
CREATE TABLE `wio_struct_type` (
  `id` INT(11) NOT NULL AUTO_INCREMENT ,
  `name` VARCHAR(64) NOT NULL ,
  `struct_type` VARCHAR(32) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

```sql
CREATE TABLE `wio_struct_node_type` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `name` VARCHAR(64) NOT NULL ,
    `struct_type` VARCHAR(32) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

```sql
CREATE TABLE `wio_struct_node` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_type_id` INT(11) NOT NULL ,
    `name` VARCHAR(64) NOT NULL ,
    `lat` FLOAT( 10, 6 ) NOT NULL ,
    `lng` FLOAT( 10, 6 ) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

```sql
CREATE TABLE `wio_struct_link` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_parent_id` INT(11) NOT NULL ,
    `node_children_id` INT(11) NOT NULL ,
    `link_type` INT(3) NOT NULL ,
    `link_direct` INT(3) NOT NULL ,
    `generated_automaticly` INT(3) NOT NULL ,
    PRIMARY KEY (`id`)
);
```


```sql
CREATE TABLE `wio_struct_node_state_type` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `name` VARCHAR(64) NOT NULL ,
    PRIMARY KEY (`id`)
);
```

```sql
CREATE TABLE `wio_struct_node_state` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_state_type_id` INT(11) NOT NULL ,
    `node_state_data` VARCHAR(255) NOT NULL ,
    PRIMARY KEY (`id`)
);
```
