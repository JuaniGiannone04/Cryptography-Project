# Criptography Project

Estructura inicial para un proyecto Java orientado a objetos que podrá reunir
distintos algoritmos criptográficos y operaciones sobre palabras y textos. Este
repositorio contiene únicamente carpetas y documentación: todavía no hay clases
ni algoritmos implementados.

## Estructura

```text
src/
├── main/
│   ├── java/com/criptography/project/
│   │   ├── algorithm/
│   │   │   ├── asymmetric/
│   │   │   ├── classical/
│   │   │   ├── hashing/
│   │   │   └── symmetric/
│   │   ├── application/
│   │   ├── exception/
│   │   ├── io/
│   │   ├── model/
│   │   └── service/
│   └── resources/
└── test/
    └── java/com/criptography/project/
        ├── algorithm/
        ├── application/
        ├── model/
        └── service/
```

## Responsabilidad de las carpetas

- `algorithm/`: implementaciones futuras, separadas por familia. `classical/`
  puede alojar algoritmos clásicos; `symmetric/` y `asymmetric/`, algoritmos
  reversibles; `hashing/`, funciones hash.
- `application/`: punto de entrada y coordinación de la aplicación.
- `model/`: objetos de dominio para mensajes, claves y resultados.
- `service/`: casos de uso que conectarán la entrada del usuario con los
  algoritmos.
- `io/`: lectura y presentación de palabras, textos y, si se necesita,
  archivos.
- `exception/`: excepciones propias del proyecto.
- `resources/`: recursos de la aplicación.
- `src/test/`: futuras pruebas, separadas del código principal.

Cuando se implementen los algoritmos, el diseño podrá definir operaciones
comunes de cifrado y descifrado para los algoritmos reversibles. Las funciones
hash son de una sola vía y no ofrecen descifrado.
# Cryptography-Project
