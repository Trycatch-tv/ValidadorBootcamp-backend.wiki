## Scrapy

### Cómo crear e iniciar un ambiente virtual creado

#### Windows

- `python -m venv validador-bootcamps`
- `validador-bootcamps\Scripts\activate`
- para salir `deactivate`

### Linux

### Cómo instalar scrapy añadirlo a las dependencias

- `pip install scrapy`
- `pip freeze > requirements.txt`


## Jest

### Ejecución

- Para ejecutar todos los tests en el directorio actual:
`jest`
`npx jest`

- Para ejecutar todos los tests con la extensión `.spec.ts`:
`npx jest -t '/*.spec.ts'`

- Para ignorar todos los archivos en la carpeta node_modules:
`npx jest -i 'node_modules/'`

- Para ejecutar un test específico:
`npx jest src/my-test.spec.ts`

- Para ejecutar un conjunto de tests:
`npx jest src/tests/my-suite.spec.ts`

- Para ejecutar tests en paralelo:
`npx jest --maxWorkers=4`

- Para ejecutar tests en un entorno controlado:
`npx jest --watchAll`