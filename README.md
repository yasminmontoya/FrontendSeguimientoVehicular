# Seguimiento Vehicular: frontend móvil

Interfaz móvil del sistema **Seguimiento Vehicular**, con la que los clientes de un taller consultan sus vehículos y el estado de los mantenimientos. Consume la API REST del proyecto [SeguimientoVehiculo](https://github.com/yasminmontoya/SeguimientoVehiculo).

Proyecto académico de 2017.

## Pantallas

- Inicio de sesión
- Registro de usuario
- Recuperación de contraseña
- Principal: lista de vehículos del usuario
- Agregar, editar y eliminar vehículos
- Mantenimientos: estado de los servicios de cada vehículo

## Tecnologías

HTML5 · CSS · JavaScript · [Phonon](https://phonon.quarkdev.com/) (framework para apps web móviles)

## Estructura

```
index.html   Punto de entrada
app.js       Navegación y lógica de cada pantalla
tpl/         Plantillas HTML de cada pantalla
dist/        Archivos de Phonon (CSS, JS y fuentes)
```

## Cómo ejecutarlo

1. Ten corriendo el backend [SeguimientoVehiculo](https://github.com/yasminmontoya/SeguimientoVehiculo).
2. Sirve esta carpeta con cualquier servidor estático, por ejemplo:
   ```bash
   npx serve .
   ```
3. Abre la dirección que muestra la terminal, de preferencia en vista móvil.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
