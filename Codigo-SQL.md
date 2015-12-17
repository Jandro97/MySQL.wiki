# Codigo SQL

**Crear Base de datos Nueva:**  

create database NombreBBDD

**Crear Tabla Nueva:**  
   
create table NombreTabla  
(NombreCampo Atrib(),  
NombreCampo Atrib()  
)  
**ej:**  
create table cliente  
( DNI varchar(12) integer,  
Nombre varchar(25)  
)  
**Agregar campo clave a tabla ya existente**  
alter table NombreTabla  
add primary key(NombreCampo)  
**ej:**  
alter table cliente  
add primary key(DNI)  
**Eliminar campo clave de tabla ya existente**  
alter table NombreTabla    
drop primary key(NombreCampo)  
**Modificar longitud del campo de una tabla ya existente**    
alter table NombreTabla  
modify NomCampo TipoDato(Numero de longitud)    
**ej:**  
alter table Cliente  
modify DNI varchar(12)  