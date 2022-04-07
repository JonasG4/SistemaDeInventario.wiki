# Descargar repositorio
Creen una nueva carpeta llamada `proyectos` donde ustedes quieran. Abran esa carpeta en Visual Studio Code, y en las opciones de la barra superior vayan a `Terminal` -> `New Terminal`, y ahí harán el clone del repositorio escribiendo la siguiente línea.
```console
git clone https://github.com/JonasG4/SistemaDeInventario.git
```

# Instalar dependencias
Una vez descargado el proyecto será necesario instalar las dependencias con `npm`. Primero muévanse a la carpeta raíz del proyecto:
```console
cd ./SistemaDeInventario
```
Ahora instalen todas las dependencias del `package.json`
```console
npm install
```
# Configurar base de datos
## Configurar usuario `postgres`
Sera necesario que cambien la contraseña para el usuario `postgres` para eso primero abrirán el cmd e iniciaran sesión postgres
```console
psql -U postgres
```
```console
ALTER USER postgres WITH PASSWORD 'postgres';
```
Si les imprime el mensaje de `ALTER ROLE` significa que se actualizó correctamente. El cambio de contraseña de usuario solo afectará el acceso al servidor `localhost` por tanto, al entrar a pgAdmin la `master password` sigue siendo la misma de siempre, ésta no cambia. 

## Crear modelos
Una vez 
*Los `--attributes` no deben llevar espacios en blanco*
```console
npx sequelize-cli model:generate --name Usuarios --attributes nombre:string,apellido:string,id_rol:integer,estado:boolean 
```

## Hacer migraciones
En el proyecto en la carpeta `dal` > `migrations` hay archivos que son los esquemas que se crearan en la base de datos como tablas. Estas migrations están basadas en los archivos modelos que están en la carpeta `models`. Para que la migración se aplique y se creen las tablas en la base de datos será necesario ejecutar el siguiente comando:
```console
npx sequelize-cli db:migrate
```
