#Requerimientos

create database VentaAutomoviles
go
use VentaAutomoviles
go
--------------------------------------------- Creacion de tablas ------------------------------------------------------------------------
create table  Vendedor
(
    VendedorId int identity (1,1),
	VendedorNombre Nchar(10),
	VendedorApellidos nchar (15),
	VendedorFechaNacimiento  date,
	VendedorDNI  char (8),
	VendedorDireccion nchar (20),
	VendedorCorreo nchar (20),
	VendedorTelefono  char (12),
	VendedorSexo char  (1),
	VendedorSueldo float
	Constraint VendedoresPK Primary key (VendedorId)
)
go
create table Cliente 
(
	ClienteId int identity(1,1)  ,
	ClienteNombre Nchar(10),
	ClienteApellidos nchar (15),
	ClienteDNI  char (8),
	ClienteDireccion nchar (20),
	ClienteTelefono  char (12),
	ClienteCorreo nchar (20),
	ClienteSexo char  (1),
	ClienteTipo nchar (20)
	Constraint	ClientePK Primary key (ClienteId)
) 
go
create table Pedido
(
	PedidoId int identity(1,1),
	PedidoFechaEntrega date ,
	PedidoFechaCompra date ,
	PedidoEstado nchar(5),
	PedidoMonto numeric(9,2) , 
	Pedidoigv  numeric(9,2),
	PedidoMontoTotal  numeric(9,2),
	ClienteId int ,
	VendedorId int,
	Constraint	PedidoPK Primary key (PedidoId),
	Constraint ClienteFK Foreign key (ClienteId) references Cliente(ClienteId),
	Constraint  VendedorFK Foreign key ( VendedorId) references  Vendedor(VendedorId),
	) 
go
create table Automovil
(
	AutomovilId int identity(9,2) ,
	AutomovilModelo varchar(20),
	AutomovilColor  varchar(20),
	AutomovilPrecio numeric (9,2),
	AutomovilMotor varchar(20),
	AutomovilAfabricacion date,
	AutomovilDescripcion varchar(20),
	AutomovilImagen  varchar(100),
	Constraint AutomovilPK Primary key (AutomovilId),
) 
go
create table   LineaPedido
(	 
	LineaPedidoCantidad   numeric (9,0), 
	LineaPedidoPrecio numeric (9,2),
	AutomovilId int  ,
	PedidoId int ,
	Constraint	 LineaPedidoPK Primary key (AutomovilId,PedidoId),
	Constraint AutomovilIdFK Foreign key (AutomovilId) references Automovil(AutomovilId),
	Constraint PedidoIdFK Foreign key ( PedidoId) references  Pedido(PedidoId),
	) 
go


