# PreParcial-T2

Se realizara el pre parcial de segundo corte de DOSW

## Punto 1
Identifique las funcionalidades que se piden para el sistema de SportLife y listelas en una matriz de trazabilidad que le permita entender cuáles son
las más prioritarias, cuáles son las que bloquean a otras o son derivadas de otras funcionalidades.


| ID      | Funcionalidad                         | Prioridad | Bloqueada por  | Desbloquea | Descripcion de la funcionalidad                                                                                            |
|---------|---------------------------------------|-----------|----------------|------------|----------------------------------------------------------------------------------------------------------------------------|
| **F01** | Regsitrp de usuarios                  | Alta      | Ninguna        |            |Una funcion para que el usuario pueda registrarse, es importante ya que sin cuenta no podria existir la sesion ni la compra |
| **F02** | Autentificación de usuarios           | Alta      | F-01           |            |Para que otros usuarios no puedan tener acceso a otras cuentas                                                             |
| **F03** | Busqueda de productos                 | Alta      | F-02           |            |Para ver el catalogo de productos                                                                                          |
| **F04** | Detalles del producto                 | Alta      | F-02/F-03      |            |Para que el usuario pueda revisar el precio, stock o descripcion del producto antes de comprarlo                           |
| **F05** | Carrito de compra                     | Alta      | F-02/F-03/F-04 |            |Ya que es la parte central al almacenar los productos a comprar                                                            |
| **F06** | Agregar producto al carrito           | Alta      | F-02/F-03/F-04 |            |Para manejar una especie de flujo de compra                                                                                |
| **F07** | Resumen del carrito                   | Alta      | F-05/F-06      |            |Para que el usuario pueda revisar la orden antes de hacer la compra                                                        |
| **F08** | Modificar o eliminar item del carrito | Media     | F-06 /F07      |            |Para que el usuario pueda elejir en cualquier momento si no quiere algun producto de los que selecciono                    |
| **F09** | Genera orden de compra                | Alta      | F-06           |            |Es importante ya que es la forma de representar la transacción                                                             |
| **F10** | Procesar pago                         | Alta      | F-09           |            |Para generar la transaccion                                                                                                |

# Analisis tecnico por funcionalidad

## F01 Registro de usuarios

### a. Verbo HTTP

POST

### b. ¿Es idempotente?

No, ya que cada llamada crea un usuario nuevo o falta con conflicto si el correo existente

### c. Razon tecnica

POST, porque crea un nuevo usuario y si se enviara la solicitud dos veces, la otra fallara porque ya existe

### d. Datos de entrada y Salida

| Entrada  | Tipo   | Obligatorio | Descripcion           |
|----------|--------|-------------|-----------------------|
| name     | String | si          | El nombre del usuario | 
| email    | String | si          | Correo electronico    | 
| password | String | si          | Contraseña            | 

Salida

| Propiedad | Tipo     | Descripcion |
|-----------|----------|------------|
| name      | String   | El nombre del usuario | 
| email     | String   | Correo electronico | 
| password  | String   | Contraseña            | 


### e. Ejemplo de entrada y salida

Entrada
{ "name": "Juan Pérez", "email": "juan@email.com", "password": "Secure123!" }

Salida
{ "id": "3fa85f64-...", "name": "Juan Pérez", "email": "juan@email.com"}

### f. Validacion de inputs

name: solo pueden ser letras y no puede estar vacio
email: con un formato en especifico
password: minimo de 8 caracteres incluyendo nuemros

### g. Codigos HTTP
| Escenario  | Codigo | Mensaje                              |
|------------|--------|--------------------------------------|
| Happy Path | 201    | proceso fue exitoso                  | 
| email      | 400    | Los datos no cumplen el formato      | 
| password   | 409    | Ya exsite una ceunta con este correo |
| email      | 500    | Error del servidor                   |

## F02

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F03

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F04

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F05

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F06

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F07

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F08

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F09

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP


## F10

### a. Verbo HTTP

### b. ¿Es idempotente?

### c. Razon tecnica


### d. Datos de entrada


### e. Ejemplo de entrada


### f. Validacion de inputs


### g. Codigos HTTP

## 3. Diagrama de componentes general del sistema

### 

## 4. Diagrama de componentes especificos del sistema 

###

## 5. Genera el diagrama de clases de los modelos

###

## 6. Diagrama de Bases de datos

### a. Modelo Realcional



### b. Modelo no relacional

## 7. ¿Que tipo de seguridad se debería implementar en la aplicación de SportLife y que ventajas a nivel de seguridad le ofrece?

Utilizaria JWT, para encriptar Crypt y HTTPS. 

ya que con esto nos aseguramos de que la contraseña sea segura, los datos estan cifrados  

## 8. ¿Cuáles Roles identifica en el caso de estudio, y en qué funcionalidades debería tener permisos?

Solo serian dos roles la de los clientes y la de los Administradores

- El registro lo pueden hacer los dos
- Ver los productos tambien los pueden hacer los dos
- Carrito, ordenes y los pagos, solo los deberia poder realizar el cleinte
- CRUD de los prodcutos los podria realizar un Administrador
- Ver las ordenes tambien solo lo podria hacer un Administrador


## 9. ¿Cómo se implementa TLS/SSL en una API Rest y qué ventajas ofrece para la aplicación?

Tenemos que obtener el certificado SSL y Configurar la *application.properties*, despues de esto redirigimos el HTTP a HTTPS.
Las ventajas que tiene es que los datos estan cifrados por contraseñas y evita que los usuarios puedan ser suplantados

## 10. ¿Por qué es importante usar CORS en una API Rest?

- Hace que el fornt pueda utilizar la API desde otro origen
- Controla que sitios pueden llamar a la API
- Sin esto el navegador bloquea las peticiones

## 11. Pantallas de Figma

Registro

Login

Listado de productos (con filtros/búsqueda)

Detalle del producto

Carrito de compras

Confirmación/Resumen de orden

Pago

Resultado (éxito o rechazo)