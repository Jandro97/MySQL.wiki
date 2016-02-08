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
  
**Modificar campo de una tabla ya existente**      
Update NombreTabla Set NombreColumna='NombreNuevo'
where NombreCampClaveArticuloaModificar='ClaveArticuloaModificar'  
  
**ej:**  
UPDATE Articulos SET Nombre = 'Impresora Laser'  
WHERE Clave_articulo = '6'      
  
**Llaves Foraneas(Tabla ya existente)**  
ALTER TABLE NombreTablaAModificar  
ADD FOREIGN KEY (CampoCLaveParaRelacionar) REFERENCES OtraTablaParaRelacion (CampDeDichaTablaParaRelacion);  
  
**ej:**  
ALTER TABLE Cliente
ADD FOREIGN KEY (DNI) REFERENCES Pedido (DNI_Cliente);  
  
**Borrar Llave Foranea**  
ALTER TABLE  
NombreTabla DROP FOREIGN KEY;      
  
**Insertar datos en una tabla**  
insert into NombreTabla(CampoDondeAñadirInfo,CampoDondeAñadirInfo,CampoDondeAñadirInfo)  
values('InformacionParaAñadirEnCampo','InformacionParaAñadirEnCampo', 'InformacionParaAñadirEnCampo');  
  
**ej:**  
insert into Producto(Cod_Prod,Descripcion,Precio,stock)  
values('01','Figura de accion Darth Vader', '50.99','100');    
  
**Borrar datos de una tabla**  
DELETE FROM nombre_de_tabla WHERE condiciones  
**ej:**  
delete from Articulos where id=6    
  
**Consultas**  
Select ColumnasMostradasEnConsulta    
From NombreTabla    
where CampoParaComparar Condicion 'DatoCondicion'  
      
**ej:**    
Select *  
From Pedido  
where Cod_Producto = '01' 

**Consultas sin repeticiones**  
Select distinct    
From NombreTabla    
where CampoParaComparar Condicion 'DatoCondicion'    
  

**Consultas con datos que empiecen con una letra/Nombre en concreto**  
Select ColumnasMostradasEnConsulta      
From NombreTabla    
where Campo like 'DatoCondicon%'  
  
**ej:**    
Select *  
From Pedido  
where Nombre like = 'M%'
  
**Consultas ordenadas alfabeticamente**  
Select *    
From NombreTabla    
order by Nombrecolumna (desc en el caso de ordenarlo descendente)  
  
**Consultar el promedio**  
Select AVG(ColumnaParaElPromedio)  
From NombreTabla  
  
**ej:**  
Select AVG(Precio)  
From Articulos  

**Limitar busqueda**  
Select *  
From NombreTabla
Limit numerodecasillas  
  
**ej:**  
Select *    
From Articulos    
limit 5   
  
**Fecha actual del sistema**  
Select current_date();  

**Mostrar dos celdas en una**
SELECT concat( campo1, " ", campo2 )  
FROM nombretabla  

**ej:**  
SELECT concat( nombre, " ", apellido )  
FROM Jugador  

**Busqueda de campos vacios**  
SELECT *  
FROM nombretabla  
where campoabuscar is null   
  
**ej:**  
SELECT *  
FROM Equipo  
where web_oficial is null   
  
  
**Obtener datos excepto de algunos** 
SELECT *  
FROM nombre tabla 
WHERE campoacomparar NOT IN ('campoaexcluir', 'campoaexcluir')  
  
**ej:**  
SELECT *  
FROM Equipo  
WHERE ciudad NOT IN ('Valencia', 'Madrid')   

**Buscar datos entre un rango**  
SELECT *
FROM nombretabla
WHERE campo between iniciodelrango and finrango  
  
**ej:**  
SELECT *  
FROM Partido  
WHERE fecha between 2011-11-01 and 2011-11-30  
  
**Mostrar campos que empiecen por una letra especifica (F)**  
SELECT *  
FROM Jugador  
WHERE nombre REGEXP '^F'

**con varias letras**
SELECT *  
FROM Jugador  
WHERE nombre REGEXP [^F|^C]
(otra opcion es poniendo un or)  
  

**Mostrar campos que terminen por una letra especifica (a)**  
SELECT *  
FROM Jugador  
WHERE nombre REGEXP 'a$'  
  
**Mostrar campos con numero determinado de caracteres**  
    
SELECT *    
FROM Jugador     
WHERE nombre REGEXP '^....$'    
(Cada punto hace referencia a un caracter)  

**Insertar datos de una tabla a otra**
(Las tablas tienen que ser identicas)  
  
INSERT INTO Nombre_Tabla_para_pegar_datos  
Select*
From Nombre_Tabla_para_copiar_datos  
where Condicion
        
