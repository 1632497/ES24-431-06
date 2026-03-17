| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **CAS D'ÚS**             |       Registrar Distància                                                                   |
| **Versió Num.**          |               1                                                              |
| **Data**                 |                12/06                                                             |
| **Autors**               |               Ivan i Arnau                                                              |
| **Descripció**           |                 El sistema ha de registrar la distància recorreguda pel transportista durant el lliurament                                                           |
| **Actors**               |      Transportista                                                                  |
| **Precondició**          |    S'ha d'haver assignat una comanda a un transportista                                                                         |
| **Flux principal**       |                    1. El transportista inicia el lliurament i activa el sistema de geolocalització
|                          |                    2. La plataforma comença a registrar la posició del transportista
|                          |                    3. El transportista recull la comanda de la botiga
|                          |                    4. El transportista lliura la comanda al client
|                          |                    5. El transportista marca la comanda com a lliurada                                              
|                          |                    6. La plataforma registra la distància total recorreguda des de la botiga fins al client
| **Subfluxos**            |             1. Si el transportista fa múltiples lliuraments en una ruta, la plataforma registra la distància de cada lliuramen
| **Fluxos alternatius**   |            1. Si el sistema de geolocalització falla:  |
|                          |                1.1. El transportista pot introduir manualment la distància recorreguda  |
| **Postcondició**         |            La distància recorreguda ha estat registrada en el sistema                                                                 |
| **Requeriments no funcionals** |                                     
| **Prioritat**            |   Normal                                                                       |
| **Comentaris**           |                                                                             |
