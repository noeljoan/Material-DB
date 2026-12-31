<div align="center">

# 🧱 Material DB

**La base de datos de materiales en cuatro idiomas para diseño, cálculo e ingeniería de materiales**

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español**

![Idiomas](https://img.shields.io/badge/Idiomas-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![Licencia](https://img.shields.io/badge/Licencia-propietaria-lightgrey)

### 🌐 [Sitio web: material-data-management.netlify.app](https://material-data-management.netlify.app)

</div>

---

## 💡 Acerca de

Las propiedades de los materiales suelen estar dispersas en fichas técnicas, hojas de cálculo y archivos de simulación. Material DB las reúne en **un solo lugar**, con su origen, revisión y estado de aprobación.

## ✨ Funciones

| Área | Qué ofrece |
|---|---|
| 🔩 **Materiales** | Número, designación corta, grupo, composición química, propiedades mecánicas y físicas, calidad de los datos, estado |
| 📈 **Curvas** | Wöhler, tensión-deformación, fluencia, TTT/CCT, Jominy, curvas en función de la temperatura, etc. |
| 🗂️ **Grupos de materiales** | Catálogo estándar en 4 idiomas, importación/exportación, propuesta de grupo asistida por IA |
| 📚 **Normas y documentos** | Registro con PDF adjunto, estado, sucesor, **títulos en DE/EN/FR/ES** |
| 🏷️ **Listas de códigos** | Estado de tratamiento, recubrimiento, semiproducto, proveedor: 4 idiomas, importación/exportación, plantilla Excel |
| 🧪 **Reglas de efecto de elementos** | Influencia de los elementos de aleación, visibles en 4 idiomas, traducciones ampliables |
| 🧮 **Asistente de propiedades** | Estimación de propiedades mediante fórmulas aproximadas para FAT y CAE |
| 🔁 **Intercambio de datos** | Archivo de material FAT (`.fat`, `.ffd` solo lectura), exportación CAE (ANSYS, Creo, SolidWorks, Abaqus, Nastran, LS-DYNA), paquete de intercambio SAP (CSV, opcional), Excel/ODS/CSV, ficha técnica PDF |
| ✅ **Control de calidad** | Errores, advertencias y avisos sobre los datos |
| 👥 **Multiusuario** | Inicio de sesión, roles, bloqueos, registro de auditoría |

## 🎯 De un vistazo

- Aplicación de escritorio e interfaz web
- Uso local (SQLite) o en servidor (PostgreSQL)
- Interfaz completa en alemán, inglés, francés y español (inglés, francés y español a partir del paquete Professional)
- Flujo de aprobación con revisiones y registro de auditoría
- Cuatro paquetes (Standard, Professional, Engineering, Enterprise) y módulos opcionales: no todas las funciones están en todos los paquetes, ver [paquetes](https://material-data-management.netlify.app/#packages)

> [!IMPORTANT]
> **Nota:** Los valores estimados no sustituyen a las mediciones, las normas ni los datos del fabricante. Haz que un especialista los revise antes de usarlos en cálculos.

## 🖼️ Capturas de pantalla

*Todas las imágenes muestran valores de demostración inventados. No son valores de norma ni sirven para cálculos. Las capturas muestran la interfaz en alemán.*

### Lista de materiales y curvas
![Ventana principal con lista de materiales y curva tensión-deformación](docs/img/uebersicht.png)
*La curva tensión-deformación es una aproximación a partir de valores característicos, no una curva medida.*

### Comparación de materiales
![Gráfico de resistencia a la tracción y límite elástico de cuatro materiales](docs/img/vergleich.png)

### Interfaz web
![Interfaz web con búsqueda y composición química de un material](docs/img/web.png)

### Revisión y aprobación
![Historial de aprobación con envío, revisión y aprobación](docs/img/freigabe.png)

### Asistente de propiedades de materiales
<img src="docs/img/assistent.png" width="480" alt="Asistente de propiedades de materiales con valores estimados y observaciones">

---

## 👤 Trayectoria

Material DB es un desarrollo de **Noel Joan** y se basa en más de 35 años de experiencia industrial, de ellos más de 15 en ingeniería, datos de materiales y desarrollo relacionado con SAP. La aplicación se diseñó y desarrolló en unos 7 meses.

## 📬 Disponibilidad

Este repositorio presenta el producto y **no contiene código fuente**. **Ofrecemos presentaciones y demostraciones en vivo bajo petición.** Para concertar una o consultar sobre licencias, contacta por correo electrónico o a través de la web.

✉️ Correo: [materialdb@outlook.com](mailto:materialdb@outlook.com)

➡️ **[Solicitar una demostración en el sitio web](https://material-data-management.netlify.app/#contact)**

## 📄 Licencia

**Software propietario, todos los derechos reservados.** Su uso, modificación y distribución requieren un contrato de licencia por escrito. Consulta [COPYRIGHT.txt](COPYRIGHT.txt); los componentes de terceros figuran en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan

</div>
