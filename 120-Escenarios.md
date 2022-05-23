## 120 Escenarios como estrategia de pruebas con pool de datos

| N°  | Escenario                                                                           | Estratégia de Pool de datos | Tipo de Escenario | Aplicación de Pruebas |
| --- | ----------------------------------------------------------------------------------- | --------------------------- | ----------------- | --------------------- |
| 1   | Login con datos aleatorios                                                          | Aleatorio                   | Positiva          | Cypress               |
| 2   | Login sin email                                                                     | Aleatorio                   | Negativa          | Cypress               |
| 3   | Login sin password                                                                  | Aleatorio                   | Negativa          | Cypress               |
| 4   | Login con data                                                                      | Aleatorio                   | Negativa          | Cypress               |
| 5   | Login con números                                                                   | Aleatorio                   | Negativa          | Cypress               |
| 6   | Login con strings largos                                                            | Aleatorio                   | Negativa          | Cypress               |
| 7   | Login con strings cortos                                                            | Aleatorio                   | Positiva          | Cypress               |
| 8   | Login con numero en el email                                                        | Aleatorio                   | Negativa          | Cypress               |
| 9   | Login con solo números en el password                                               | Aleatorio                   | Negativa          | Cypress               |
| 10  | Creación miembro, todos los campos en blanco                                        | A priori                    | Negativa          | Cypress               |
| 11  | Creación miembro, email en blanco                                                   | A priori                    | Negativa          | Cypress               |
| 12  | Creación miembro, email con formato invalido                                        | A priori                    | Negativa          | Cypress               |
| 13  | Creación miembro, email con formato valido, etiqueta no vacía y los demás en blanco | A priori                    | Positiva          | Cypress               |
| 14  | Creación miembro, longitud nombre menor por 1 a la longitud máxima                  | A priori                    | Negativa          | Cypress               |
| 15  | Creación miembro, longitud nombre igual a la longitud máxima                        | A priori                    | Positiva          | Cypress               |
| 16  | Creación miembro, longitud nombre mayor a la longitud máxima                        | A priori                    | Negativa          | Cypress               |
| 17  | Creación miembro, valor etiqueta: espacio en blanco                                 | A priori                    | Positiva          | Cypress               |
| 18  | Creación miembro, longitud de email menor por 1 a la longitud máxima                | A priori                    | Positiva          | Cypress               |
| 19  | Creación miembro, longitud de email igual a la longitud máxima                      | A priori                    | Positiva          | Cypress               |
| 20  | Creación miembro, longitud de email mayor a la longitud máxima                      | A priori                    | Negativa          | Cypress               |
| 21  | Creación miembro, longitud de nombre de email menor en 1 a la longitud máxima       | A priori                    | Negativa          | Cypress               |
| 22  | Creación miembro, longitud de nombre de email igual a la longitud máxima: 64        | A priori                    | Negativa          | Cypress               |
| 23  | Creación miembro, longitud de nombre de email mayor en 1 a la longitud máxima: 64   | A priori                    | Negativa          | Cypress               |
| 24  | Creación miembro, email sin nombre                                                  | A priori                    | Negativa          | Cypress               |
| 25  | Creación miembro, email sin dominio                                                 | A priori                    | Negativa          | Cypress               |
| 26  | Creación miembro, nombre email con solo símbolos incluido paréntesis                | A priori                    | Negativa          | Cypress               |
| 27  | Creación miembro, nombre email con solo símbolos sin paréntesis                     | A priori                    | Negativa          | Cypress               |
| 28  | Creación miembro, nombre email empieza en letra siguen símbolos incluido paréntesis | A priori                    | Negativa          | Cypress               |
| 29  | Creación miembro, nombre email empieza en letra siguen símbolos sin paréntesis      | A priori                    | Negativa          | Cypress               |
| 30  | Creación miembro, nombre email con el símbolo corchete                              | A priori                    | Negativa          | Cypress               |
| 31  | Creación miembro, nombre email con: menor que o mayor que                           | A priori                    | Negativa          | Cypress               |
| 32  | Creación miembro, nombre email con: dos puntos                                      | A priori                    | Negativa          | Cypress               |
| 33  | Creación miembro, nombre email con: punto y coma                                    | A priori                    | Negativa          | Cypress               |
| 34  | Creación miembro, nombre email con: coma                                            | A priori                    | Negativa          | Cypress               |
| 35  | Creación miembro, nombre email con: un punto                                        | A priori                    | Negativa          | Cypress               |
| 36  | Creación miembro, nombre email con: dos puntos seguidos                             | A priori                    | Negativa          | Cypress               |
| 37  | Creación miembro, email con: dos @'                                                 | A priori                    | Negativa          | Cypress               |
| 38  | Creación miembro, longitud nota menor por 1 a la longitud máxima                    | A priori                    | Positiva          | Cypress               |
| 39  | Creación miembro, longitud nota igual a la longitud máxima                          | A priori                    | Positiva          | Cypress               |
| 40  | Creación miembro, longitud nota mayor por 1 a la longitud máxima                    | A priori                    | Negativa          | Cypress               |
| 41  | Crea diez Miembros de DataPool Apriori                                              | A priori                    |                   | Cypress               |
| 42  | Prueba creación miembro repetido                                                    | A priori                    | Positiva          | Cypress               |
| 43  | Conteos no coinciden despues de eliminar miembro                                    | A priori                    | Negativa          | Cypress               |
| 44  | Conteos no coinciden despues de crear miembro                                       | A priori                    | Negativa          | Cypress               |
| 45  | Modificar Miembro                                                                   | A priori                    | Positiva          | Cypress               |
| 46  | Borrar Miembro                                                                      | A priori                    | Positiva          | Cypress               |
| 47  | Verifica Creación de Miembros                                                       | A priori                    | Positiva          | Cypress               |
| 48  | Etiquetar Miembros                                                                  | A priori                    | Positiva          | Cypress               |
| 49  | Crear post con titulo y descripción vacía                                           | A priori                    | Positiva          | PlayWrigth            |
| 50  | Crear post con titulo válido                                                        | A priori                    | Positiva          | PlayWrigth            |
| 51  | Crear post con titulo inválido                                                      | Aleatorio                   | Negativa          | PlayWrigth            |
| 52  | Publicar post sin titulo                                                            | Aleatorio                   | Negativa          | Cypress               |
| 53  | Crear post titulo con caracteres especiales                                         | Pseudo aleatorio            | Positiva          | PlayWrigth            |
| 54  | Crear post con url válida                                                           | Pseudo aleatorio            | Positiva          | PlayWrigth            |
| 55  | Crear post con url vacía                                                            | A priori                    | Negativa          | PlayWrigth            |
| 56  | Crear post con url invalida por valor                                               | A priori                    | Negativa          | PlayWrigth            |
| 57  | Crear post con url invalida por longitud                                            | Aleatorio                   | Negativa          | PlayWrigth            |
| 58  | Programar publicación de post con fecha y hora valida                               | Aleatorio                   | Positiva          | PlayWrigth            |
| 59  | Programar publicación de post con fecha y hora en el pasado                         | Aleatorio                   | Negativa          | PlayWrigth            |
| 60  | Programar publicación de post con formato de fecha invalido                         | Pseudo aleatorio            | Negativa          | PlayWrigth            |
| 61  | Programar/desprogramar/publicar post con fecha y hora invalida                      | Aleatorio                   | Negativa          | PlayWrigth            |
| 62  | Programar publicación de post con formato de hora invalido                          | Aleatorio                   | Negativa          | PlayWrigth            |
| 63  | Crear post con tag aleatorio válido                                                 | Pseudo aleatorio            | Positiva          | PlayWrigth            |
| 64  | Crear post con tag aleatorio inválido                                               | Aleatorio                   | Negativa          | PlayWrigth            |
| 65  | Crear post con tag existente                                                        | A priori                    | Positiva          | PlayWrigth            |
| 66  | Publicar post sin author                                                            | A priori                    | Negativa          | PlayWrigth            |
| 67  | Publicar post sin contenido                                                         | Aleatorio                   | Negativa          | Cypress               |
| 68  | Publicar post con titulo largo                                                      | Aleatorio                   | Positiva          | Cypress               |
| 69  | Publicar post con contenido largo                                                   | Aleatorio                   | Positiva          | Cypress               |
| 70  | Publicar post con titulo corto                                                      | Aleatorio                   | Positiva          | Cypress               |
| 71  | Publicar post con titulo y contenido                                                | Aleatorio                   | Positiva          | Cypress               |
| 72  | Publicar post con author aleatorio                                                  | Pseudo aleatorio            | Negativa          | PlayWrigth            |
| 73  | Crear post con metadata title vació                                                 | A priori                    | Positiva          | PlayWrigth            |
| 74  | Crear post con metadata title válido                                                | Pseudo aleatorio            | Positiva          | PlayWrigth            |
| 75  | Crear post con metadata title válido mayor a 60 caracteres                          | Aleatorio                   | Positiva          | PlayWrigth            |
| 76  | Crear post con metadata title válido mayor a 300 caracteres                         | Aleatorio                   | Negativa          | PlayWrigth            |
| 77  | Crear post con metadata description vació                                           | A priori                    | Positiva          | PlayWrigth            |
| 78  | Crear post con metadata description válido                                          | Pseudo aleatorio            | Positiva          | PlayWrigth            |
| 79  | Crear post con metadata description válido mayor a 145 caracteres                   | Aleatorio                   | Positiva          | PlayWrigth            |
| 80  | Crear post con metadata description válido mayor a 500 caracteres                   | Aleatorio                   | Negativa          | PlayWrigth            |
| 81  | Crear post con metadata url vacía                                                   | A priori                    | Positiva          | PlayWrigth            |
| 82  | Crear post con metadata url  válida                                                 | A priori                    | Positiva          | PlayWrigth            |
| 83  | Crear post con metadata url  inválida                                               | Pseudo aleatorio            | Negativa          | PlayWrigth            |
| 84  | Crear post con excerpt aleatorio                                                    | Aleatorio                   | Positiva          | PlayWrigth            |
| 85  | Crear Tag con titulo largo                                                          | Pseudo aleatorio            | Positiva          | Cypress               |
| 86  | Crear Tag con titulo corto                                                          | Pseudo aleatorio            | Positiva          | Cypress               |
| 87  | Crear Tag sin titulo                                                                | Pseudo aleatorio            | Positiva          | Cypress               |
| 88  | Crear Tag con titulo y descripción                                                  | Pseudo aleatorio            | Positiva          | Cypress               |
| 89  | Crear Tag con titulo y color                                                        | Pseudo aleatorio            | Positiva          | Cypress               |
| 90  | Crear Tag con titulo, color y descripción                                           | Pseudo aleatorio            | Positiva          | Cypress               |
| 91  | Crear Tag con color no hexadecimal                                                  | Pseudo aleatorio            | Negativa          | Cypress               |
| 92  | Crear Tag con color si hexadecimal                                                  | Pseudo aleatorio            | Positiva          | Cypress               |
| 93  | Crear Tag con descripción larga                                                     | Pseudo aleatorio            | Positiva          | Cypress               |
| 94  | Crear Tag con Descripción vacía                                                     | Pseudo aleatorio            | Positiva          | Cypress               |
| 95  | Crear Tag con color vació                                                           | Pseudo aleatorio            | Positiva          | Cypress               |
| 96  | Eliminar Tag                                                                        | Pseudo aleatorio            | Positiva          | Cypress               |
| 97  | Modificar titulo del Tag                                                            | Pseudo aleatorio            | Positiva          | Cypress               |
| 98  | Modificar color del Tag                                                             | Pseudo aleatorio            | Positiva          | Cypress               |
| 99  | Modificar descripción del Tag                                                       | Pseudo aleatorio            | Positiva          | Cypress               |
| 100 | Crear perfil con un carácter en el Tittle                                           | Aleatorio                   | Positiva          | Cypress               |
| 101 | Crear perfil con 150 carácter en el Tittle                                          | Aleatorio                   | Positiva          | Cypress               |
| 102 | Crear perfil con 151 carácter en el Tittle                                          | Aleatorio                   | Negativa          | Cypress               |
| 103 | Crear perfil con email y password                                                   | Aleatorio                   | Negativa          | Cypress               |
| 104 | Crear perfil con un carácter en  password                                           | Aleatorio                   | Positiva          | Cypress               |
| 105 | Crear perfil con 9 carácter en  password                                            | Aleatorio                   | Positiva          | Cypress               |
| 106 | Crear perfil con 10 carácter en  password                                           | Aleatorio                   | Positiva          | Cypress               |
| 107 | Crear perfil con 500 carácter en  password                                          | Aleatorio                   | Negativa          | Cypress               |
| 108 | Modificar nombre  del perfil                                                        | Pseudo aleatorio            | Positiva          | Cypress               |
| 109 | Modificar password  del perfil                                                      | Pseudo aleatorio            | Positiva          | Cypress               |
| 110 | Crear perfil con metadata  location valido                                          | Pseudo aleatorio            | Positiva          | Cypress               |
| 111 | Crear perfil con metadata  Facebook valido                                          | Pseudo aleatorio            | Positiva          | Cypress               |
| 112 | Crear perfil con metadata  name valido                                              | Pseudo aleatorio            | Positiva          | Cypress               |
| 113 | Crear perfil con metadata  slug valido                                              | Pseudo aleatorio            | Positiva          | Cypress               |
| 114 | Crear perfil con metadata  website valido                                           | Pseudo aleatorio            | Positiva          | Cypress               |
| 115 | Crear perfil con metadata  twitter válido                                           | Pseudo aleatorio            | Positiva          | Cypress               |
| 116 | Crear perfil con metadata  bio válido                                               | Pseudo aleatorio            | Positiva          | Cypress               |
| 117 | Crear perfil con metadata  location inválido                                        | Pseudo aleatorio            | Negativa          | Cypress               |
| 118 | Crear perfil con metadata  bio inválido                                             | Pseudo aleatorio            | Negativa          | Cypress               |
| 119 | Crear perfil con metadata  slug inválido                                            | Pseudo aleatorio            | Negativa          | Cypress               |
| 120 | Crear perfil con metadata  name inválido                                            | Pseudo aleatorio            | Negativa          | Cypress               |