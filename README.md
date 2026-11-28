# Sistema de Gestión de Asistencia

Aplicación de consola en Java para administrar alumnos, materias, comisiones y el registro de asistencia, con persistencia en **MySQL** vía **JDBC**.

Proyecto académico grupal de la cátedra **Programación 2** — Tecnicatura Superior en Programación, UTN Facultad Regional Mar del Plata (2026).

---

## Funcionalidades

- Login de usuarios con nombre y contraseña.
- Gestión de alumnos (nombre, apellido, año de ingreso).
- Alta de materias, con tipo de materia.
- Alta de comisiones y de clases individuales.
- Inscripción de alumnos a una comisión o clase.
- Registro de asistencia por sesión y fecha (presente / ausente).
- Cada usuario administra únicamente sus propias materias.

## Stack

| Componente | Tecnología |
|---|---|
| Lenguaje | Java (JDK 21+) |
| Base de datos | MySQL 8 |
| Acceso a datos | JDBC — `Connection`, `PreparedStatement`, `ResultSet` |
| Arquitectura | Patrón DAO por entidad + capa de gestores |
| IDE | IntelliJ IDEA |

## Estructura del proyecto

```
src/
├── Main.java                  # Punto de entrada: login → menú
├── Models/                    # Entidades del dominio
│   ├── Usuario, Alumno, Materia, Comision, ClaseIndividual
├── Gestores/                  # Lógica de aplicación y sesión
│   ├── Login, Gestora, Menu, Verificador
├── Persistence/               # Acceso a datos (patrón DAO)
│   ├── ConexionDB             # Conexión y creación del esquema
│   ├── AlumnoDAO, MateriaDAO, ComisionDAO,
│   │   ClaseIndividualDAO, UsuarioDAO
├── Enums/                     # ETipoMateria
├── Interfaces/                # ICursable, IElegible, ITieneNombre
└── Exceptions/                # Excepciones propias del dominio
```

## Base de datos

El esquema se crea solo en el primer arranque: `ConexionDB.inicializar()` ejecuta `CREATE DATABASE IF NOT EXISTS` y `CREATE TABLE IF NOT EXISTS`, así que no hace falta correr ningún script a mano.

```
usuarios ─┬─ alumnos ──────────────────┐
          └─ materias ─ cursables ─────┼─ cursable_alumnos
                                       ├─ clases_individuales
                                       ├─ comisiones
                                       └─ asistencia_sesiones ── asistencia_detalle
```

**Decisiones de diseño**

- **UUID (`CHAR(36)`) como clave primaria** en lugar de autoincrementales: los identificadores se generan en la aplicación, no dependen de la base.
- **Claves foráneas con `ON DELETE CASCADE`**: eliminar un usuario borra en cascada sus alumnos, materias, cursables y asistencias asociadas.
- **Tabla `cursables`** unifica comisiones y clases individuales bajo un mismo concepto; `comisiones` y `clases_individuales` guardan solo lo específico de cada tipo.
- **`UNIQUE (cursable_id, fecha)`** en `asistencia_sesiones`: impide registrar asistencia dos veces para la misma comisión en la misma fecha.
- **Claves primarias compuestas** en las tablas de relación (`cursable_alumnos`, `asistencia_detalle`), que evitan duplicados por diseño.

## Cómo ejecutarlo

1. Requisitos: **JDK 21+** y **MySQL 8** en ejecución.
2. Clonar el repositorio y abrirlo en IntelliJ IDEA.
3. Agregar el conector **`mysql-connector-j`** al proyecto (*File → Project Structure → Libraries*).
4. Configurar host, usuario y contraseña en `src/Persistence/ConexionDB.java`.
5. Ejecutar `Main.java`. La base y sus tablas se crean automáticamente.

## Limitaciones conocidas

- Interfaz de consola: sin GUI ni API HTTP.
- Credenciales de la base hardcodeadas en `ConexionDB`, pensado para un entorno de laboratorio; en producción irían en variables de entorno.
- Contraseñas almacenadas y comparadas en texto plano — habría que hashearlas (BCrypt) antes de usar esto en un entorno real.
- Sin tests automatizados.

## Autores

Trabajo práctico grupal — [Ignacio Vila](https://github.com/Nickydos123) y [MLN-git](https://github.com/MLN-git).
