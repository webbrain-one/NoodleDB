

# **🍜 NoodleDB – Una Base de Datos Ligera Basada en Archivos en C#**  

### **🚀 Descripción General**  
**NoodleDB** es un sistema de base de datos ligero y basado en archivos implementado en **C#**. Te permite almacenar, gestionar y recuperar datos estructurados utilizando un formato de archivo `.ndb` simple y legible por humanos. Soporta **múltiples tablas, operaciones CRUD y cifrado opcional** para mantener tus datos seguros.  

---

## **📌 Características**  
✅ **Simple y Ligero** – Sin dependencias, solo C# y E/S de archivos.  
✅ **Múltiples Tablas** – Almacena datos estructurados en tablas separadas.  
✅ **Operaciones CRUD** – Crea, lee, actualiza y elimina registros fácilmente.  
✅ **Formato Legible por Humanos** – Los archivos `.ndb` son de texto plano y fáciles de depurar.  
✅ **Soporte para Cifrado (Próximamente 🔒)** – Protege tu base de datos con cifrado AES.  

---

## **📂 Formato de Archivo NoodleDB (`.ndb`)**  
Ejemplo de un **archivo NoodleDB**:  
```
# NoodleDB v1.0

[TABLE: Users]
columns: ID | Name | Age | Email
1 | Alice | 25 | alice@example.com
2 | Bob | 30 | bob@example.com
3 | Charlie | 22 | charlie@example.com

[TABLE: Products]
columns: ProductID | Name | Price | Stock
101 | Laptop | 1200 | 5
102 | Mouse | 25 | 50
103 | Keyboard | 45 | 30
```

---

## **🛠️ Instalación**  
1. Clona el repositorio:  
   ```sh
   git clone https://github.com/aasemshokr/NoodleDB.git
   cd NoodleDB
   ```
2. Abre el proyecto en **Visual Studio** o cualquier **IDE de C#**.  
3. Compila y ejecuta el proyecto.  

---

## **🔹 Uso**  

### **1️⃣ Inicializar NoodleDB**  
```csharp
NoodleDatabase db = new NoodleDatabase("database.ndb");
```

### **2️⃣ Crear una Tabla**  
```csharp
db.CreateTable("Users", new List<string> { "ID", "Name", "Age", "Email" });
```

### **3️⃣ Insertar un Registro**  
```csharp
db.InsertRecord("Users", new Dictionary<string, string> { 
    { "ID", "1" }, { "Name", "Alice" }, { "Age", "25" }, { "Email", "alice@example.com" } 
});
```

### **4️⃣ Leer una Tabla**  
```csharp
List<Record> users = db.ReadTable("Users");
foreach (var user in users)
{
    Console.WriteLine(user);
}
```

### **5️⃣ Actualizar un Registro**  
```csharp
db.UpdateRecord("Users", "ID", "1", new Dictionary<string, string> { { "Age", "26" } });
```

### **6️⃣ Eliminar un Registro**  
```csharp
db.DeleteRecord("Users", "ID", "1");
```

### **No olvides guardar los cambios**  
```csharp
db.SaveDatabase();
```

---

## **🔒 Próximas Características**  
- **Cifrado AES** para archivos `.ndb`  
- **Indexación para Consultas Más Rápidas**  
- **Lenguaje de Consultas Básico (NQL) para Filtrar Datos**  

---

## **📜 Licencia**  
Este proyecto está licenciado bajo la **Licencia MIT**. Siéntete libre de modificarlo y usarlo en tus proyectos.  

---

## **🤝 Contribuciones**  
¡Las contribuciones son bienvenidas! Siéntete libre de enviar solicitudes de extracción (pull requests) o abrir incidencias.  

---

## **👨‍💻 Autor**  
**Aasem Shokr** – *Informático, Ingeniero de Software*
