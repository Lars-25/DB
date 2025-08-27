## 1. Conceptos Básicos

### 1.1 Datos e Información

- **Datos:**  
  - Unidad más básica de la información..  
  - Minima unidad de informacion de una BD.
  - Pueden ser números, textos, imágenes, registros de transacciones, etc.
  - **Ejemplo en bases de datos:** Un sistema de inventarios almacena datos como `ProductoID: 1023`, `Nombre: Laptop Dell`, `Precio: 15,000 MXN`.
- **Información:**  
  - Conjunto relacionado con un proposito.
  - Conjunto organizado de datos que tiene utilidad.
  - Los datos adquieren relevancia y propósito cuando se estructuran y procesan para generar conocimiento.
  - **Ejemplo en bases de datos:** Un reporte de ventas generado a partir de datos de transacciones puede mostrar que "El producto más vendido del mes es la Laptop Dell".

- **Base de Datos**
  - Una base de datos es un conjunto organizado de información que permite almacenar, gestionar y recuperar datos de manera eficiente. Se usa en múltiples ámbitos como:

    - Aplicaciones móviles.
    - Sistemas bancarios.
    - Comercio electrónico.
    - Administración de empresas.

### 1.2 Propósito y Valor de la Información

- **Propósito:**
  - La utilidad y relevancia de la información residen en su capacidad para apoyar la toma de decisiones.
  - Facilitar la toma de decisiones en negocios, optimizar procesos y resolver problemas.  
  - **Ejemplo en bases de datos:** Un gerente usa una base de datos para analizar las ventas del mes y decidir si necesita aumentar el inventario de ciertos productos.
- **Transformación:**  
  - Los datos por sí solos no tienen relevancia; es necesario convertirlos en información a través de procesos de estructuración y análisis.
  - **Proceso:** Datos → Procesamiento → Información → Conocimiento.  
  - **Herramientas:** Algoritmos de minería de datos, modelos estadísticos, SGBD.

---

## 2. Sistemas de Información

### 2.1 Definición y Componentes

- **Sistemas de Información (SI):**  
  - Conjunto de elementos que permiten almacenar, procesar y distribuir información de manera eficiente.  
  - **Componentes clave:**  
    1. **Hardware:** Servidores, discos duros, redes.
    2. **Software:** SGBD: MySQL, PostgreSQL, Oracle, aplicaciones.
    - **SGBD (Sistema de Gestión de Bases de Datos):**  
    - Recibe los datos de las aplicaciones.  
    - Se conecta con la base de datos para actualizarla y protegerla (seguridad, integridad y consistencia).
    - **Funciones principales:**  
    - Almacenar y recuperar datos.
    - Garantizar ACID (Atomicidad, Consistencia, Aislamiento, Durabilidad).
    - Gestionar concurrencia y permisos.
    
    3. **Personas:** Usuarios, administradores, analistas.
    4. **Procesos:** Flujos de trabajo, reglas de negocio, políticas de seguridad.

- **Ejemplo:** Un sistema ERP (Enterprise Resource Planning) almacena datos sobre ventas, compras, logística y recursos humanos en una base de datos centralizada.

### 2.2 Roles y Usuarios en Sistemas de Información

- **Administrador (Admin/DBA):**  
  - Supervisa a los usuarios, administra el SGBD, define los permisos y realiza el monitoreo y análisis del sistema para garantizar la seguridad.
  - **Ejemplo:** Un DBA gestiona una base de datos de una tienda en línea y realiza respaldos diarios para evitar pérdida de información.
- **Usuarios Internos:**  
  - Crean, codifican, implementan y manipulan la base de datos.  
  - Diseñan la estructura y mantienen la integridad del sistema.
- **Usuarios Externos:**  
  - Acceden a la base de datos de manera indirecta, generalmente a través de aplicaciones, sin tener acceso directo.  

---

## 3. Tipos de Sistemas de Información

- **Información Gerencial:**  
  - Vista global de la organización, ayuda a la toma de decisiones estratégicas.
- **Información Ejecutiva:**  
  - Información contable y financiera relevante para la alta dirección.
- **Información Operativa:**  
  - Relacionada con los sistemas de producción y operaciones diarias.

| Tipo           | Objetivo                                  | Ejemplo en bases de datos         |
|---------------|------------------------------------------|----------------------------------|
| **Operacional** | Automatizar procesos diarios            | Sistema de ventas POS            |
| **Gerencial**  | Apoyar decisiones tácticas              | Dashboards de rendimiento       |
| **Estratégico**| Decisiones a largo plazo                | Análisis de mercado global      |
| **Ejecutivo**  | Resúmenes para alta dirección           | Reportes financieros anuales    |

---

## 4. Metadatos

### 4.1 Definición y Funciones

- **Metadatos:**  
  - "Dato que describe datos".  
  - Incluye detalles como el nombre del campo, tipo de dato, restricciones, etc.
  - Describen estructura, formato y restricciones de los datos.

  - **Ejemplo en bases de datos:**  
    - Nombre de una columna (`Fecha_Nacimiento`).
    - Tipo de dato (`DATE`).
    - Restricción (`NOT NULL`).

- **Base de Datos Autodescriptiva:**  
  - La información sobre la estructura (metadatos) se almacena dentro de la misma base de datos, permitiendo su autodescripción.
  - **Ventaja:** Facilita el mantenimiento y la escalabilidad.  
  - **Ejemplo:** Tabla `INFORMATION_SCHEMA` en MySQL.

- **Ejemplo real:** Un sistema de gestión hospitalaria usa metadatos para definir los tipos de datos permitidos en los registros de pacientes.

---

## 5. Historia y Evolución de las Bases de Datos

### 5.1 Evolución Histórica

| Época    | Tecnología                   | Limitaciones                           |
|----------|------------------------------|----------------------------------------|
| **1960s**| Archivos planos (CSV, texto) | Redundancia, inconsistencia            |
| **1970s**| Modelo jerárquico (IBM IMS)  | Estructura rígida (árbol)              |
| **1980s**| Modelo relacional (SQL)      | Revolución en flexibilidad y consultas |
| **2000s**| NoSQL, Big Data              | Escalabilidad horizontal               |

### 5.2 Modelos Pioneros

**MIS (Management Integrated System) de IBM:**  
  - Primer sistema con estructura general basado en el modelo jerárquico (tipo árbol).
- **Modelo de Redes (CODASYL):**  
  - **Estructura:** Grafos con registros interconectados.  
  - **Uso histórico:** Sistemas bancarios y reservas aéreas.
- **Modelo Relacional (Edgar F. Codd):**  
  - **Ventaja:** Independencia entre datos y aplicaciones.  
  - **Álgebra relacional:** Operadores como `SELECT`, `JOIN`, `UNION`.

---

## 6. Lenguajes en Bases de Datos

### 6.1 Clasificación de Lenguajes SQL

- **DDL (Data Definition Language):**  
  - Permite definir la estructura de la base de datos.
- **DML (Data Manipulation Language):**  
  - Se utiliza para manipular los datos.
- **DCL (Data Control Language):**  
  - Gestiona los permisos y la seguridad .
- **PL (Programming Language):**  
  - Lenguajes de programación específicos o procedimientos almacenados que permiten operaciones más complejas y control de procesos (ej.: PL/SQL en Oracle).

| Tipo | Comandos                      | Funciones |
|------|--------------------------------|-----------|
| **DDL** | `CREATE`, `ALTER`, `DROP`    | Definir esquemas |
| **DML** | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Manipular datos |
| **DCL** | `GRANT`, `REVOKE`            | Controlar accesos |
| **TCL** | `COMMIT`, `ROLLBACK`         | Gestionar transacciones |

### 6.2 Consideraciones en el Uso de Lenguajes
- **Estructuración de consultas:**  
  - Importante para asegurar que se extraiga y manipule la información correcta.
- **Validación de metadatos:**  
  - Verificar que los metadatos sean correctos y que los tipos de datos correspondan a la realidad.
- **Control de permisos:**  
  - Asegurar que solo usuarios autorizados puedan ejecutar determinadas operaciones.

### 6.3 Ejemplo de Consulta SQL


``` python
print()

```


```sql
-- Crear tabla de clientes
CREATE TABLE Clientes (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50) NOT NULL
);

-- Insertar datos
INSERT INTO Clientes (ID, Nombre) VALUES (1, 'Juan Pérez');

-- Consultar clientes
SELECT * FROM Clientes;

-- Consulta con JOIN
SELECT Pedidos.ID, Clientes.Nombre 
FROM Pedidos 
INNER JOIN Clientes ON Pedidos.ClienteID = Clientes.ID;
```

---

## 7. Modelo Relacional y Normalización

### 7.1 Conceptos Clave

- **Clave Primaria (PK):**  
  Atributo único que identifica registros (ej.: DNI).  
  **Regla:** No puede ser NULL y debe ser única.  
- **Clave Foránea (FK):**  
  Atributo que referencia la PK de otra tabla.  
  **Ejemplo:** DepartamentoID en la tabla Empleados.  

### 7.2 Conceptos del Modelo Relacional  
- **Tablas:** Conjunto de datos organizados en filas (registros) y columnas (atributos).  
- **Relaciones:** Conexiones entre tablas mediante claves primarias (PK) y foráneas (FK).  

### 7.3 Normalización  

- **Objetivo:** Eliminar redundancias y asegurar la integridad de los datos.  

- **1NF (Primera Forma Normal):**  
  Cada campo debe contener un solo valor y cada registro debe ser único.  
  **Problema:** Un campo almacena múltiples valores (ej.: varios teléfonos en una sola celda).  
  **Solución:** Dividir los valores en registros separados, asegurando la atomicidad de los datos(Separar en filas únicas por teléfono).  

- **2NF (Segunda Forma Normal):**  
  Los atributos deben depender completamente de la clave primaria y no solo de una parte de ella.  
  **Problema:** En una tabla con clave primaria compuesta, algunos atributos dependen solo de una parte de la clave en lugar de toda la clave.  
  **Solución:** Separar los atributos en nuevas tablas donde cada campo dependa exclusivamente de su clave primaria.  

- **3NF (Tercera Forma Normal):**  
  Eliminación de dependencias transitivas, de manera que cada tabla dependa solo de su clave primaria.  
  **Problema:** Un atributo no clave depende de otro atributo no clave en lugar de la clave primaria(La ciudad depende de Código Postal, no directamente de la PK).
  **Solución:** Mover estos atributos a una nueva tabla para que solo dependan de la clave primaria(Crear la tabla `CódigosPostales`).

- **BCNF (Forma Normal de Boyce Codd):**
  Existen 2 o mas llaves candidatas 
  Existe un atributo comun
  **Problema:** Existen 2 o mas llaves candidatas.
  Existe un atributo comun
  **Solución:** Rechazar la clave primaria, elegir otra 

| NControl    | Idioma | Instructor    |
|----------|----------|-----------|
| 23120123 | Inglés | Charles |
| 23120125 | Inglés | Mary |
| 23120125 | Francés | Pierre |
| 23120130 | Francés | Pierre |
| 23120135 | Francés | André |     

______

| Carrera    | Piloto | Lugar   |
|----------|----------|-----------|
| GP Morelia | Brayan | 1 |
| GP Morelia | Candido | 2 |
| GP Zamora | Candido | 2 |
| GP Zamora | Brayan | 3 |
| GP Uruapan | Candido | 1 | 
| GP Uruapan | Vizaith | 2 | 

(carrera, lugar)-> Piloto | ✓

(Carrera, Piloto)-> Lugar | ✓

Como se consulta la BD?

llave primaria y la otra como indice alterno


___

## 8. Arquitectura y Niveles de Abstracción

### 8.1 Niveles de Vista en una Base de Datos
- **Nivel Físico:**  
  - Donde se almacena la información en el disco y se gestionan los buffers en memoria (RAM) para acelerar el acceso.
- **Nivel Conceptual:**  
  - Representación global de la estructura de la base de datos (procesador de consultas).
- **Nivel de Vista:**  
  - Cómo las aplicaciones y usuarios interactúan con la base de datos.

### 8.2 Componentes Adicionales
- **Buffer:**  
  - Segmento de memoria (RAM) donde se cargan temporalmente los datos para un acceso más rápido.
- **Punto de Guardado (Savepoint):**  
  - Permite marcar estados en la base de datos para facilitar la recuperación.
- **Log de Transacciones:**  
  - Registro (bitácora) de todas las operaciones para garantizar la recuperación y consistencia mediante operaciones UNDO y REDO.

### 8.3 Arquitectura ANSI/SPARC

| Nivel      | Descripción                                 | Ejemplo                                 |
|------------|---------------------------------------------|-----------------------------------------|
| **Físico** | Almacenamiento en disco (archivos, índices) | datafile01.dbf en Oracle                |
| **Conceptual** | Esquema global (tablas, relaciones)      | Diagrama ER                             |
| **Vistas** | Perspectivas específicas para usuarios      | Vista `Ventas_2023` para el área financiera |

---



## 9. Seguridad, Concurrencia y Recuperación

### 9.1 Seguridad y Control de Accesos
- **Permisos y Privilegios:**  
  - Definidos a través de DCL para controlar el acceso de cada usuario.
- **Encriptación:**  
  - Algoritmos comunes: AES-256 (datos en reposo), TLS (datos en tránsito) para proteger datos sensibles.
- **Roles de Usuarios:**  
  - **Administrador:** Configura y supervisa el sistema.  
  - **Usuario Interno:** Tiene acceso a modificar y estructurar la base de datos.  
  - **Usuario Externo:** Accede de forma restringida mediante aplicaciones.

### 9.2 Backups

- **Tipos de Backups:**
  - **Completo:** Copia total de la base de datos.
  - **Incremental:** Solo los cambios desde el último backup.
  - **Ejemplo:** Un banco realiza backups diarios para evitar la pérdida de información financiera.

### 9.3 Recuperación y Concurrencia
- **Transacciones ACID:**  
  - Aseguran que las operaciones sean atómicas, consistentes, aisladas y duraderas.
- **Gestor de Concurrencia:**  
  - Define prioridades y controla el acceso simultáneo para evitar conflictos.
  - **Bloqueos (Locks):**
  - Nivel de bloqueo: Fila vs. tabla.
  - **Ejemplo:** Bloquear una fila durante una transacción de pago.
- **Niveles de Aislamiento:**
  - **Read Committed:** Evita lecturas de datos no confirmados.
  - **Serializable:** Mayor consistencia, menor rendimiento.
- **Sistema de Recuperación:**  
  - Utiliza logs, puntos de guardado y técnicas de UNDO/REDO para restaurar la base de datos a un estado consistente en caso de fallos.

### 9.4 Mecanismos de Seguridad

- **Autenticación y Permisos:**
  - Se usa `GRANT` y `REVOKE` en SQL para otorgar y restringir accesos.
  - **Ejemplo:** Un usuario de una tienda en línea puede ver productos pero no modificar precios.

---

### 10.1 Análisis y Modelado

- **Entidad:** Objeto con existencia propia (ej.: Producto, Empleado).
- **Relación:** Asociación entre entidades (ej.: Empleado trabaja_en Departamento).
- **Cardinalidad:**
  - **1:1:** Un empleado tiene un único contrato.
  - **1:N:** Un cliente realiza muchos pedidos.
  - **N:M:** Un estudiante se matricula en muchos cursos.

- **Identificación de Entidades y Subentidades:**  
  - Ejemplo: Clientes, Vendedores, Productos.  
  - Una entidad representa un objeto o concepto relevante para el usuario.
- **Relaciones entre Entidades:**  
  - Definir cómo se relacionan (directa o indirectamente) las distintas entidades.
- **Atributos:**  
  - Características de las entidades (identificadores, descriptivos).

### 10.2 Buenas Prácticas en el Diseño
- **Clarificar el Modelo:**  
  - Unificar nombres y evitar ambigüedades.
- **Catálogo y Documentación:**  
  - Mantener un registro que evite inconsistencias y facilite el mantenimiento.
- **Análisis de Necesidades y Requisitos:**  
  - Entrevistar a usuarios, investigar antecedentes y documentar el proceso para asegurar que la base de datos responda a las necesidades reales.

### 10.3 Herramientas de Diseño

- **Software:** MySQL Workbench, Lucidchart, ERwin.
- **Prácticas recomendadas:**
  - Validar esquemas con usuarios finales.
  - Utilizar *naming conventions* (ej.: snake_case para nombres de tablas).

---

## 11. Estrategias de Implementación y Tendencias

### 11.1 Consideraciones Técnicas
- **Infraestructura:**  
  - Servidores potentes, firewalls y estrategias de respaldo (backup) para garantizar alta disponibilidad y seguridad.
- **Sistemas Distribuidos y en la Nube:**  
  - Bases de datos distribuidas y servicios en la nube (por ejemplo, Amazon RDS, Google Cloud SQL, Firebase) que permiten escalar y asegurar la información.
- **Tecnologías Emergentes:**  
  - Evaluar tendencias como NoSQL, bases de datos orientadas a objetos, y data warehousing.

### 11.2 Tecnologías Emergentes

- **Bases de Datos NoSQL:**
  - **Documentales:** MongoDB (JSON-like).
  - **Grafos:** Neo4j (para redes sociales, recomendaciones).
- **Cloud Databases:**
  - **Ventajas:** Escalabilidad automática, alta disponibilidad.
  - **Proveedores:** AWS Aurora, Google Cloud Spanner.

- **NoSQL:** Bases de datos flexibles para grandes volúmenes de datos (MongoDB, Cassandra).
- **Bases de datos en la nube:** Servicios como AWS RDS y Google Cloud Spanner para escalabilidad y disponibilidad.
- **IA y Big Data:** Análisis predictivo en sistemas de recomendación y minería de datos.

### 11.3 Beneficios y Retos
- **Beneficios:**  
  - Una buena base de datos y sistema de información conducen a decisiones estratégicas, mayor productividad y competitividad.
- **Retos:**  
  - Resistencia al cambio, adecuación de requerimientos y la necesidad de mantener la confidencialidad y consistencia de los datos.

### 11.4 Retos Actuales

- **Big Data:**
  - Herramientas: Hadoop, Apache Spark.
  - Desafío: Procesar terabytes en tiempo real.
- **Privacidad:**
  - Cumplir regulaciones como GDPR o HIPAA.

---

## 12. Conclusión

- **Interrelación y Consistencia:**  
  - Los datos deben estar relacionados y estructurados para garantizar la integridad y utilidad de la información.
- **Diseño y Seguridad:**  
  - Un diseño correcto, junto con medidas de seguridad (permisos, encriptación, backups) y recuperación, es fundamental para un sistema de bases de datos robusto ya que impulsa la innovación, la eficiencia operativa y la toma de decisiones.
- **Evolución y Adaptabilidad:**  
  - La tendencia es migrar a modelos distribuidos, en la nube y utilizar tecnologías que se adapten a los cambios en las necesidades del mercado.
- **El Valor de la Información:**  
  - La información es clave para tomar decisiones estratégicas y, por ello, se debe asegurar su veracidad, integridad y disponibilidad.
- **Recomendación final:**
  - Priorizar la normalización, seguridad y documentación en todo el ciclo de vida del sistema.
  