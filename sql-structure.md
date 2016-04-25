```sql
CREATE TABLE `wio_struct_type` (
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
CREATE TABLE `wio_struct_link` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_parent_id` INT(11) NOT NULL ,
    `node_children_id` INT(11) NOT NULL ,
    `link_type` INT(3) NOT NULL ,
    `link_direct` INT(3) NOT NULL ,
    `generated_automaticly` INT(3) NOT NULL ,
    PRIMARY KEY (`id`)
);

CREATE TABLE `wio_struct_node_type` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `name` VARCHAR(64) NOT NULL ,
    `struct_type` VARCHAR(32) NOT NULL ,
    PRIMARY KEY (`id`)
);

CREATE TABLE `wio_struct_node_state` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `node_state_type_id` INT(11) NOT NULL ,
    `node_state_data` VARCHAR(255) NOT NULL ,
    PRIMARY KEY (`id`)
);

CREATE TABLE `wio_struct_node_state_type` (
    `id` INT(11) NOT NULL AUTO_INCREMENT ,
    `name` VARCHAR(64) NOT NULL ,
    PRIMARY KEY (`id`)
);
