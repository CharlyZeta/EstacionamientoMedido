# Sistema de Estacionamiento Medido

> Aplicación de escritorio desarrollada en Java que gestiona el control de estacionamientos medidos con tarificación automática, reportes y gestión de datos persistente.

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-3.8+-blue.svg)](https://maven.apache.org/)
[![Database](https://img.shields.io/badge/Database-SQL-brightgreen.svg)]()

---

## 📄 Descripción

Sistema integral para la gestión de estacionamientos medidos que incluye:
- Control de acceso de vehículos
- Cálculo automático de tarifas
- Generación de recibos y reportes
- Gestión de administradores y operadores
- Persistencia de datos con SQL
- Interfaz gráfica de usuario (GUI)

---

## 🏋️ Arquitetura

```
┌───────────────────┐
│   GUI (Swing/AWT)           │
├───────────────────┤
│                              │
│   Business Logic (Java)     │
│   - Gestión de vehículos    │
│   - Cálculo de tarifas    │
│   - Reportes              │
├───────────────────┤
│                              │
│   Data Persistence (SQL)   │
└───────────────────┘
```

---

## 🚀 Tecnologías Utilizadas

- **Lenguaje**: Java 17
- **Build**: Maven
- **GUI**: Swing / AWT
- **Base de Datos**: SQL (MySQL / PostgreSQL)
- **Arquitectura**: MVC (Model-View-Controller)
- **Persistencia**: JDBC

---

## 📋 Requisitos Previos

- Java 17 o superior
- Maven 3.8+
- Base de Datos SQL instalada (MySQL o PostgreSQL)
- IDE recomendado: IntelliJ IDEA o Eclipse

---

## 🚀 Cómo Ejecutar

### 1. Clonar el repositorio

```bash
git clone https://github.com/CharlyZeta/EstacionamientoMedido.git
cd EstacionamientoMedido
```

### 2. Configurar base de datos

```bash
# Editar archivo de configuración con datos de conexión
# src/main/resources/config/database.properties
```

### 3. Compilar el proyecto

```bash
mvn clean install
```

### 4. Ejecutar la aplicación

```bash
mvn exec:java -Dexec.mainClass="com.estacionamiento.ParkingAdmin"
```

---

## 📊 Funcionalidades Principales

### Gestión de Vehículos
- [☑] Registrar entrada de vehículos
- [☑] Registrar salida de vehículos
- [☑] Cálculo automático de permanencia
- [☑] Cálculo automático de tarifa

### Reportes
- [☑] Resumen diario de ingresos
- [☑] Reporte de vehículos estacionados
- [☑] Estadísticas de ocupación
- [☑] Generación de recibos

### Administración
- [☑] Gestión de tarifas
- [☑] Gestión de usuarios
- [☑] Control de acceso
- [☑] Auditoría de transacciones

---

## 🖥️ Estructura del Proyecto

```
EstacionamientoMedido/
├── src/
│  ├── main/
│  │  ├── java/com/estacionamiento/
│  │  │  ├── models/          # Modelos de datos
│  │  │  ├── views/           # Interfaces gráficas
│  │  │  ├── controllers/    # Lógica de negocio
│  │  │  ├── database/       # Acceso a datos
│  │  │  └── ParkingAdmin.java
│  │  └── resources/
│  │     ├── config/
│  │     └── database.properties
│  └── test/
├── pom.xml                  # Dependencias Maven
├── data/                   # Scripts SQL
├── README.md               # Este archivo
└── HELP.md                 # Ayuda adicional
```

---

## 📋 Ejemplos de Uso

### Registrar entrada de vehículo

```java
Vehiculo vehiculo = new Vehiculo();
vehiculo.setPatente("ABC123");
vehiculo.setHoraEntrada(LocalDateTime.now());
vehiculo.setTarifa(100.0);

EstacionamientoService service = new EstacionamientoService();
service.registrarEntrada(vehiculo);
```

### Registrar salida y calcular costo

```java
Vehiculo vehiculo = service.obtenerVehiculo("ABC123");
vehiculo.setHoraSalida(LocalDateTime.now());

Double costo = service.calcularCosto(vehiculo);
system.out.println("Costo total: $" + costo);
```

---

## 👨‍💻 Autor

**Gerardo Maidana** (CharlyZeta)
- GitHub: [@CharlyZeta](https://github.com/CharlyZeta)
- LinkedIn: [gerardomaidana](https://www.linkedin.com/in/gerardomaidana/)
- Especialidad: Java Backend Development

---

## 📘 Licencia

Este proyecto es de uso educativo. MIT License.

---

## 🙋 Contribuciones

Pull requests bienvenidos. Para cambios mayores, abre un issue primero.

---

## 🗐️ Tips de Desarrollo

- **Compilar rápidamente**: `mvn clean compile`
- **Ejecutar tests**: `mvn test`
- **Generar JAR**: `mvn package`
- **Limpiar caché**: `mvn clean`
- **Ver dependencias**: `mvn dependency:tree`

---

**✨ Última actualización**: Noviembre 2025
