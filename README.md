# DUOC PLUS

Prototipo académico de asistencia para aplicaciones móviles. Es una versión más completa del proyecto Control 1, desarrollada con Ionic, Angular, Capacitor y SQLite.

## Funciones

- Registro e ingreso locales con SQLite.
- Lectura de códigos QR y visualización de datos de clase.
- Perfil y foro. El foro espera una API de publicaciones en `http://localhost:3000` que se ejecuta por separado.

## Ejecutar

```sh
npm ci
npm start
```

Abre `http://localhost:4200` y crea un usuario de prueba. Para generar la compilación web ejecuta `npm run build`.

## Estado del proyecto

La entrega original compiló en modo producción y abrió la pantalla de ingreso en Chrome. El flujo completo de asistencia en Android y el foro quedan pendientes de verificar. La autenticación local almacena credenciales en texto plano, por lo que esta versión está pensada para datos ficticios de prueba.
