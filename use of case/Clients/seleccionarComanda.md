### Seleccionar Comanda

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **CAS D'ÚS**             | Seleccionar comanda                                                           |
| **Versió Num.**          | 1                                                                           |
| **Data**                 | 17/04/2024                                                                  |
| **Autors**               | Bessy Yorleny Salgado Rodriguez                                             |
| **Descripció**           | Permetre als usuaris/client fer una comanda de productes a las botigues per la plataforma.                          |
| **Actors**               | Client                                                                    |
| **Precondició**          | L'usuari ha d'estar registrat i loguejat en la plataforma.                 |                                                                            |
| **Flux principal**       | 1. L'usuari tria una de les ofertas mostradas en la pltaforma.           |
|                          | 2. L'usuari introdueix la quantitat que vol dels productes.
|                          | 3. La platforma calculara i mostrarà al client el preu total de la comanda.
|                          | 4. L'usuari confirma la comanda i es registra a la pltaforma.
|                          | 5. La plataforma procedera al pagament i enviamnet de la comanda.
|                          | 5. La plataforma actualitzarà el estat de la comanda a "En preparació".
|                          | 6. La plataforma mostrarà el comprovant de pagament de la comanda.
| **Subfluxos**            |                                                                 |
| **Fluxos alternatius**   | -  Si la plataforma no confirma el pagament es mostrarà un missatge de error i tornara a seleccionar comanda.                                                                     |
| **Postcondició**         | .  |
| **Requeriments no funcionals** | -                                                                     |
| **Prioritat**            | Normal                                                                      |
| **Comentaris**           | - 