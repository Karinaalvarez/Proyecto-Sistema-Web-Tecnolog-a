# **Sistema Web de Tecnología**

Sistema web desarrollado para la gestión y administración de información relacionada con el área de tecnología.

La aplicación cuenta con una interfaz web y utiliza una base de datos desarrollada en **SQL Server** llamada **PatitoFeo**.

---

## **Tecnologías Utilizadas**

* **ASP.NET**
* **C#**
* **SQL Server**
* **HTML**
* **CSS**
* **JavaScript**
* **Bootstrap**
* **Entity Framework Core**

---

## **Requisitos del Sistema**

Antes de ejecutar el proyecto, asegúrate de tener instalado:

* **Visual Studio 2022** o una versión compatible.
* **.NET SDK** compatible con el proyecto.
* **SQL Server**.
* **SQL Server Management Studio (SSMS)**.
* Los paquetes y dependencias necesarios del proyecto.

---

## **Base de Datos**

El sistema utiliza una base de datos en **SQL Server** llamada:

```text
PatitoFeo
```

La base de datos contiene la información necesaria para el funcionamiento del sistema web.

Para utilizar correctamente la aplicación:

1. Instala y configura **SQL Server**.
2. Abre **SQL Server Management Studio (SSMS)**.
3. Crea o restaura la base de datos **PatitoFeo**.
4. Configura correctamente la cadena de conexión del proyecto.
5. Verifica que el servidor de SQL Server esté funcionando.

---

## **Configuración de la Cadena de Conexión**

La cadena de conexión se encuentra generalmente en el archivo:

```text
conection.cs
```

Ejemplo:

```
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=PatitoFeo;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
``` 

> **Nota:** La cadena de conexión puede variar dependiendo de la configuración de SQL Server utilizada.

---



1. Abre la solución del proyecto en **Visual Studio**.

2. Restaura las dependencias necesarias:

```bash
dotnet restore
```

3. Configura la conexión con la base de datos **PatitoFeo**.

4. Verifica que **SQL Server** esté funcionando.

5. Ejecuta el proyecto desde **Visual Studio**

---

## **Documentación del Sistema**

Para conocer detalladamente el funcionamiento y la configuración del sistema, consulta los manuales incluidos en este repositorio.

### **Manual Administrador**

El **Manual Administrador** contiene información sobre el panel administrativo donde agrega toda la informacion 


### **Manual de Usuario**

El **Manual de Usuario** contiene información sobre:

* Acceso al sistema.
* Uso de las diferentes funcionalidades.
* Navegación por la aplicación.
* Gestión de información.
* Procedimientos para utilizar el sistema.

📄 **[Ver Manual de Usuario](Manual de Usuario.pdf)**

---

### **Manual Técnico**

El **Manual Técnico** contiene información relacionada con:

* Instalación del sistema.
* Configuración del entorno.
* Configuración de la base de datos.
* Arquitectura del sistema.
* Tecnologías utilizadas.
* Estructura del proyecto.
* Configuración técnica.
* Mantenimiento del sistema.

📄 **[Ver Manual Técnico](ManualTenico-GestionTienda.pdf)**

---

## **Estructura del Repositorio**

```text
Sistema-Tecnologia/
├── Manuales/
│   ├── Manual de Usuario.pdf
│   └── Manual Técnico.pdf
│
├── Proyecto/
│   └── Código fuente del sistema
│
├── Base de Datos/
│   └── Script de la base de datos
│
└── README.md
```


---

## **Características Principales**

El sistema web permite gestionar información relacionada con el área de tecnología mediante una interfaz web conectada a una base de datos en **SQL Server**.

Entre sus principales características se encuentran:

* **Gestión de información**.
* **Interfaz web**.
* **Conexión con SQL Server**.
* **Almacenamiento de datos en la base de datos PatitoFeo**.
* **Módulos de administración**.
* **Operaciones CRUD**.

---

## **Solución de Problemas**

Si tienes problemas para ejecutar el sistema, consulta primero el:

📄 **Manual Técnico**

Si necesitas aprender a utilizar las funciones del sistema, consulta el:

📄 **Manual de Usuario**

---

## **Descripción del Proyecto**

El **Sistema Web de Tecnología** es una aplicación desarrollada para facilitar la gestión de información mediante una plataforma web conectada a una base de datos en **SQL Server**.

La aplicación utiliza la base de datos **PatitoFeo** y cuenta con documentación técnica y de usuario que explica detalladamente la instalación, configuración, funcionamiento y uso del sistema.

Para obtener información detallada sobre la instalación y utilización de la aplicación, consulta los manuales PDF incluidos en este repositorio.
