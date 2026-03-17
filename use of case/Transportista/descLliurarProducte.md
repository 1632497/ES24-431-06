| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **CAS D'ÚS**             |        Lliure Producte                                                                     |
| **Versió Num.**          |               1                                                              |
| **Data**                 |                12/06                                                             |
| **Autors**               |               Ivan i Arnau                                                              |
| **Descripció**           |                 El transportista o la botiga ha de lliurar el producte al client                                                            |
| **Actors**               |      Transportista i botiga                                                                   |
| **Precondició**          |    S'ha d'haver fet i acceptar una comanda anteriorment                                                                         |
| **Flux principal**       |                    1. El transportista recull la comanda a la botiga
|                          |                    2. La botiga actualitza l'estat de la comanda a "En preparació"
|                          |                    3. El transportista lliura la comanda al client.
|                          |                    4. El client confirma la recepció de la comanda.
|                          |                    5. El transportista marca la comanda com a lliurada a la plataforma.                                                  
|                          |                    6. La plataforma actualitza l'estat de la comanda a "Lliurada".
|                          |                    7. La plataforma desa l'estat de la comanda a la base de dades.
| **Subfluxos**            |             1. El client rep una notificació de l'estat de la comanda a través de l'aplicació 
|                          |             2. El client pot veure la localitzacio del transportista en temps real|
| **Fluxos alternatius**   |             1. Si la recepció de la comanda falla, el client notifica un problema amb la comanda, el transportista retorna la comanda a la botiga, la botiga actualitza l'estat de la comanda a "Retornada", i la plataforma desa l'estat de la comanda a la base de dades
|                          |             2. Si no hi ha transportista, l'entrega la fa la botiga
|                          |                
| **Postcondició**         |                   L'estat de la comanda es registra correctament a la base de dades                                                          |
| **Requeriments no funcionals** |                                     
| **Prioritat**            |   Alta                                                                          |
| **Comentaris**           |                                                                             |
