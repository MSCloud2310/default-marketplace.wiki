| Método | URI                                                      | Significado                                                                                |
|--------|----------------------------------------------------------|--------------------------------------------------------------------------------------------|
| GET    | /users                                                   | Obtener todos los usuarios del sistema                                                     |
| POST   | /users                                                   | Agregar un usuario al sistema                                                              |
| GET    | /users?role={role}                                       | Obtener todos los usuarios de un rol en específico (provider, customer)                    |
| GET    | /users/{id_user}                                         | Obtener el usuario identificado por id_user                                                |
| PUT    | /users/{id_user}                                         | Actualizar el usuario identificado por id_user                                             |
| DELETE | /users/{id_user}                                         | Eliminar el usuario identificado por id_user                                               |
| GET    | /users/{id_user}/cart                                    | Obtener el carrito de compras del usuario id_user                                          |
| POST   | /users/{id_user}/cart                                    | Agregar un item al carrito de compras del usuario id_user                                  |
| DELETE | /users/{id_user}/cart                                    | Vacíar el carrito de compras del usuario id_user                                           |
| GET    | /users/{id_user}/cart/{id_item}                          | Obtener el item id_item del carrito de compras del usuario id_user                         |
| PUT    | /users/{id_user}/cart/{id_item}                          | Actualizar el item id_item del carrito de compras del usuario id_user                      |
| DELETE | /users/{id_user}/cart/{id_item}                          | Eliminar el item id_item del carrito de compras del usuario id_user                        |
| POST   | /users/{id_user}/cart/payment                            | Realizar el pago del carrito de compras del usuario id_user                                |
| GET    | /users/{id_user}/orders                                  | Obtener todas las órdenes del usuario id_user                                              |
| GET    | /users/{id_user}/orders/{id_order}                       | Obtener la orden id_order del usuario id_user                                              |
| GET    | /services                                                | Obtener todos los servicios                                                                |
| POST   | /services                                                | Agregar un servicio                                                                        |
| GET    | /services?category={category}                            | Obtener todos los servicios de una categoría espec´ífica (Transport, Feeding, etc.)        |
| GET    | /services?filter=...                                     | Obtener los servicios que coinciden con una cadena de caractéres                           |
| GET    | /services/{id_service}                                   | Obtener el servicio identificado por id_service                                            |
| PUT    | /services/{id_service}                                   | Actualizar el servicio identificado por id_service                                         |
| DELETE | /services/{id_service}                                   | Eliminar el servicio identificado por id_service                                           |
| GET    | /services/{id_service}/reviews                           | Obtener las calificaciones del servicio id_service                                         |
| POST   | /services/{id_service}/reviews                           | Agregar una calificación al servicio id_service                                            |
| GET    | /services/{id_service}/reviews?sort={"old","new"}        | Obtener las calificaciones del servicio id_service ordenadas (antigua a nueva o viceversa) |
| GET    | /services/{id_service}/reviews?rating={rating}           | Obtener las calificaciones del servicio id_service cuya nota es rating                     |
| GET    | /services/{id_service}/reviews/{id_review}               | Obtener la calificación id_review del servicio id_service                                  |
| PUT    | /services/{id_service}/reviews/{id_review}               | Actualizar la calificación id_review del servicio id_service                               |
| DELETE | /services/{id_service}/reviews/{id_review}               | Eliminar la calificación id_review del servicio id_service                                 |
| GET    | /services/{id_service}/questions                         | Obtener las preguntas del servicio id_service                                              |
| POST   | /services/{id_service}/questions                         | Agregar una pregunta al servicio id_service                                                |
| GET    | /services/{id_service}/questions?solved={"true","false"} | Obtener las preguntas del servicio id_service cuyo estado de solución es true/false        |
| GET    | /services/{id_service}/questions/{id_question}           | Obtener la pregunta id_question del servicio id_service                                    |
| PUT    | /services/{id_service}/questions/{id_question}           | Actualizar la pregunta id_question del servicio id_service                                 |
| DELETE | /services/{id_service}/questions/{id_question}           | Eliminar la pregunta id_question del servicio id_service                                   |
| GET    | /services/{id_service}/orders                            | Obtener todas las órdenes del servicio id_service                                          |
| GET    | /services/{id_service}/orders/{id_order}                 | Obtener la orden id_order del servicio id_service                                          |
| GET    | /orders                                                  | Obtener todas las órdenes                                                                  |
| POST   | /orders                                                  | Agregar una orden                                                                          |
| GET    | /orders/{id_order}                                       | Obtener la orden identificada por id_order                                                 |
| PUT    | /orders/{id_order}                                       | Actualizar la orden identificada por id_order                                              |
| DELETE | /orders/{id_order}                                       | Eliminar la orden identificada por id_order                                                |
| POST   | /login                                                   | Hacer login en la aplicación                                                               |