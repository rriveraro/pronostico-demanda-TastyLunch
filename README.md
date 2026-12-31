# pronostico-demanda-TastyLunch
## Objetivo
El objetivo de este proyecto es realizar la predicción de demanda de cantidad de viandas para un negocio local llamado Tasty Lunch con un horizonte de pronostico diario y con el fin de planificar la producción para aprovechar los recursos disponibles.

## Los datos
Son obtenidos a partir de una parte de los pedidos realizados por clientes reales al negocio Tasty Lunch en un periodo que comprende desde febrero del 2026 a la actualidad. También se suman datos de campañas de paid media y datos demograficos de los clientes, anonimizados.

| Columna | Descripción | Tipo Dato |
|-----------|-----------|-----------|
| id_pedido    | id del pedido| int   |
| fecha_pedido    | Fecha en la que se realizo el pedido    | datetime    |
| fecha_entrega | Fecha de entrega del pedido | datetime |
| id_cliente | id del cliente | object|
| cant_total | Cantidad total de viandas en el pedido | int |
| precio | Precio total de pedido | float |
| nota | Aclaraciones respecto a preferencias del pedido | object | 
| sexo | Sexo del cliente (M/F) | object | 
| primer_cont | Fecha del primer contacto del cliente con Tasty Lunch | datetime |
| primer_pedido | Fecha del primero pedido del cliente | datetime |
| ultimo_pedido | Fecha del ultimo pedido del cliente | datetime |
| ads | Identifica si el cliente llego a Tasty Lunch por medio de un anuncio pago | Boolean |
| partido | Partido/Municipio al que pertenece el cliente | object |
| medio_de_pago_pref | Medio de pago usado por el cliente | object |

Periodo: Pedidos desde 04/02/2026 hasta el 21/12/2026


## Modelo elegido

## Baseline
| Baseline | Resultado | RMSE |
|-----------|-----------|-----------|
| Modelo que predice la media total | La media es 9 | 16 Viandas |
| Modelo que predice repitiendo el valor del día anterior | - | 20 Viandas |
| Modelo que predice el promedio movil de las ultimas 4 semanas (28 días, no incluye el día actual) | - | 14.93 Viandas |
## Resultado
