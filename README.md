# 🧱 CleanArchitecture Template - ASP.NET

Plantilla base para construir APIs en **ASP.NET Core** utilizando el enfoque de **Clean Architecture**, diseñada para ser reutilizable, escalable y mantenible.

---

## 🚀 Descripción

Este template proporciona una estructura organizada por capas que separa responsabilidades, facilitando el mantenimiento, las pruebas y la escalabilidad de cualquier proyecto backend.

⚠️ **Nota:**
Este template **NO incluye entidades, migraciones ni lógica de negocio**, solo la estructura base y configuración inicial.

---

## 📁 Estructura del Proyecto

```
CleanArchitecture.sln


 ├── API
 ├── Application
 ├── Infrastructure
 └── Domain
```

---

## 🧩 Capas de la Arquitectura

### 🔹 Domain

Contiene el núcleo del sistema.

* Entidades 

📌 **No depende de ningún otro proyecto**

---

### 🔹 Application

Contiene la lógica de aplicación.

* DTOs
* Interfaces de servicios
* Casos de uso (Services)
* Validaciones

📌 Depende de: `Domain`

---

### 🔹 Infrastructure

Implementaciones técnicas.

* DbContext 
* Repositorios
* Configuración de acceso a datos

📌 Depende de: `Application + Domain`

---

### 🔹 API (Presentation)

Punto de entrada de la aplicación.

* Controllers
* Middlewares
* Configuración
* Swagger

📌 Depende de: `Application + Infrastructure`

---

## 🔗 Referencias entre Proyectos

```
Application → Domain  
Infrastructure → Application + Domain  
API → Application + Infrastructure
```

---



## 🛠️ Creacion
* Crear Carpeta (Repo)
* Hacer cd al repo 

## 🛠️ Crear Solución

```bash
dotnet new sln -n CleanArchitectureTemplate
```

## 🛠️ Comandos de Creación

```bash

dotnet new webapi -n API
dotnet new classlib -n Domain
dotnet new classlib -n Application 
dotnet new classlib -n Infrastructure 
```

## 📌 Agregar proyectos a la solución

```bash
dotnet sln add API
dotnet sln add Domain
dotnet sln add Application
dotnet sln add Infrastructure
```
![Screenshot Clean Architecture](https://github.com/user-attachments/assets/d15e1ac6-9f73-4177-9239-4c1b3885cf08)

---

## 📂 Estructura Interna por Proyecto

### 🌐 API

```
Controller/
Middlewares/
```
---

### 📦 Application

```
DTOs/
Interfaces/
Mappings/
Security/
Services/
```

---

### 📦 Domain

```
Entities/
```

---

### 📦 Infrastructure

```
Persistence/
    Context/
Repository/
```
![Screenshot Structure](https://github.com/user-attachments/assets/3e25f10c-2714-4a01-a91d-96e8916e0076)

---


## 🔥 Buenas Prácticas

✔ Separación clara de responsabilidades
✔ No acoplar capas
✔ Uso de interfaces en Application
✔ Infrastructure implementa, no define
✔ API solo orquesta
✔ Código limpio y mantenible

---

## 📌 Casos de Uso

Este template es ideal para:

* Sistemas ERP
* APIs REST
* E-commerce
* SaaS

---

## 🚀 Próximos Pasos

Puedes extender este template agregando:

* Entity Framework Core
* AutoMapper
* FluentValidation
* JWT Authentication
* Manejo global de errores
* Otras (Depende del proyecyo)

---

## 👨‍💻 Autor

Desarrollado por **[Jose Guillermo]**

📧 Email: darlinguillermo@gmail.com

Plantilla creada para acelerar el desarrollo de **APIs** profesionales en **ASP.NET** siguiendo buenas prácticas de arquitectura.

---

## 📄 Licencia

Libre para uso personal y comercial.
