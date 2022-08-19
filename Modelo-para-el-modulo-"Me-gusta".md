Modelo para el modulo "Me gusta"

El concepto para el modulo "Me gusta"

## Opción extendida
Seria crear en Django un nuevo modelo que guarde objetos con los siguientes atributos
modelo:


**Likes**

parámetros:

**propiedad** - relacionado a la propiedad que se le dio like.

**usuario** - relacionado al usuario a que reacciona.

```
`CREATE TABLE `likes` (`
  ``id` int(11) NOT NULL AUTO_INCREMENT,`
  ``property_id` int(11) NOT NULL,`
  ``user_id` int(11) NOT NULL,`
  `PRIMARY KEY (`id`),`
  `UNIQUE KEY `likes_id_uindex` (`id`),`
  `KEY `status_likes_id_fk` (`property_id`),`
  `KEY `likes_status_id_fk` (`user_id`),`
  `CONSTRAINT `likes_property_id_fk` FOREIGN KEY (`property_id`) REFERENCES `property` (`id`),`
  `CONSTRAINT `likes_status_id_fk` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)`
`) ENGINE=InnoDB AUTO_INCREMENT=85 DEFAULT CHARSET=latin1;`
```

Al modelo property se debería agregar un nuevo atributo llamado likes que seria un integro que se suma cada vez que aya una reacción, esta lógica debería integrarse en la vista viewset `PropertyListView` dentro del archivo `api/views.py` 

## Opcion sensilla
El modelo likes no es necesario si no se desea almacenar el usuario que reacciona a cada propiedad, por ejemplo usuarios anónimos.