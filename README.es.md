<div align="center">

# 🧱 Material DB

**La base de datos de materiales en cuatro idiomas para diseño, cálculo e ingeniería de materiales**

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter-4B8BBE)
![DB](https://img.shields.io/badge/DB-SQLite%20%7C%20PostgreSQL-336791?logo=postgresql&logoColor=white)
![Idiomas](https://img.shields.io/badge/Idiomas-DE%20%7C%20EN%20%7C%20FR%20%7C%20ES-orange)
![Licencia](https://img.shields.io/badge/Licencia-propietaria-lightgrey)

[Funciones](#features) · [Inicio rápido](#quickstart) · [Arquitectura](#architecture) · [Multilingüismo](#languages) · [Desarrollo](#development) · [Solución de problemas](#troubleshooting) · [Licencia](#license)

</div>

---

<a id="features"></a>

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
| 🔁 **Intercambio de datos** | Archivo de material FAT (`.fat`, `.ffd` solo lectura), exportación CAE, Excel/ODS/CSV, ficha técnica PDF |
| ✅ **Control de calidad** | Errores, advertencias y avisos sobre los datos |
| 👥 **Multiusuario** | Inicio de sesión, roles, bloqueos, registro de auditoría |

---

<a id="quickstart"></a>

## 🚀 Inicio rápido

```bash
# 1. Instalar las dependencias
pip install -r requirements.txt

# 2. Actualizar el esquema de la base de datos
python -m cli.admin schema upgrade

# 3. Iniciar el servidor
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 1

# 4. Iniciar la aplicación de escritorio (en otra terminal)
python -m gui --server http://localhost:8000
```

En Windows, `server_produktiv.bat` ejecuta los pasos 2 y 3. La interfaz web está disponible en <http://localhost:8000>.

> [!TIP]
> Inicia la aplicación de escritorio solo cuando el registro del servidor muestre `Application startup complete`. En Windows basta con `--workers 1` o `2`. Más procesos tardan más en cargar y pueden provocar un `ReadTimeout` en la primera llamada.

> [!NOTE]
> Sin `--server`, la aplicación trabaja directamente con la base de datos local `data/werkstoff.db`.

---

<a id="architecture"></a>

## 🏗️ Arquitectura

```mermaid
flowchart LR
    GUI["🖥️ GUI (Tkinter)"] --> F["db_service (fachada)"]
    WEB["🌐 Web"] --> API
    F -->|local| S["werkstoff_service"]
    F -->|remote| R["remote_dienst (HTTP)"]
    R --> API["⚙️ FastAPI"]
    API --> W["dienst_api (Whitelist)"]
    W --> S
    S --> DB[("🗄️ SQLite / PostgreSQL")]
```

<details>
<summary><b>📁 Estructura de carpetas</b></summary>

| Carpeta | Contenido |
|---|---|
| `backend/` | Modelo de datos, capa de servicio, API, cálculos |
| `backend/migrationen/versions/` | Migraciones de Alembic |
| `gui/` | Interfaz de escritorio, textos en `gui/i18n.py` |
| `frontend/` | Interfaz web (`static/js/app.js`, `i18n.js`, plantillas) |
| `cli/` | Comandos de administración (`python -m cli.admin …`) |
| `app/tests/` | Pruebas (pytest) |
| `tools/` | Scripts auxiliares, p. ej. `pruefe_markenreste.py` |

</details>

El contrato entre la aplicación de escritorio y el servidor está definido en `backend/werkstoff_dienst_vertrag.py`. El servidor solo ejecuta las funciones autorizadas allí. Las funciones de solo lectura están marcadas en `backend/dienst_regeln.py`.

---

<a id="languages"></a>

## 🌍 Multilingüismo

Todo lo visible está disponible en **alemán, inglés, francés y español**.

| Nivel | Ubicación |
|---|---|
| Textos de escritorio | `gui/i18n.py` → `TEXTE`, acceso con `i18n.L("clave")` |
| Textos web | `frontend/static/js/i18n.js` |
| Datos maestros | columnas propias por idioma (`name_en`, `bedeutung_fr`, `titel_es` …) |
| Tablas de frases | `backend/phrasen*.py` (reglas, familias de materiales) |

Si falta una traducción, se muestra el **texto original en alemán**. El idioma de los diálogos de datos maestros (grupos, listas de códigos, reglas, normas, documentos) se puede elegir con independencia del idioma de la interfaz.

---

## 🗄️ Base de datos y migraciones

El esquema se gestiona con Alembic. Después de cada actualización que añada columnas:

```bash
python -m cli.admin schema upgrade   # antes crea automáticamente una copia de seguridad
```

A continuación, reinicia el servidor.

| Revisión | Contenido |
|---|---|
| `0005` | Grupos de materiales multilingües (código, nombres, descripciones, referencia normativa) |
| `0006` | Listas de códigos multilingües (`bedeutung_en/fr/es`) |
| `0007` | Títulos multilingües de normas y documentos |

---

<a id="development"></a>

## 🛠️ Desarrollo

```bash
python -m pytest app/tests -q
```

> [!NOTE]
> Algunas pruebas necesitan Tkinter, el directorio completo del proyecto (`build/`, `cli/`) o archivos de licencia. Por eso fallan en un entorno reducido (p. ej. un contenedor) aunque el código sea correcto.

**Normas de trabajo**

- ✅ Una tarea solo está terminada cuando su prueba se supera.
- 🔀 Los cambios de cálculo y los cambios de nombre van por separado.
- 🌐 Añadir siempre las nuevas claves i18n en los cuatro idiomas.
- 🧬 Toda columna nueva necesita una migración idempotente y una prueba de migración.

---

<a id="troubleshooting"></a>

## 🩺 Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| HTTP 404 en funciones nuevas | Código o esquema antiguos en el servidor → `schema upgrade` y reiniciar el servidor |
| `ReadTimeout` en el primer arranque | El servidor aún no está listo → esperar a `Application startup complete` o usar `--workers 1`. La aplicación repite automáticamente las lecturas hasta dos veces |
| Error SQL por una columna que falta | No se ha ejecutado la migración |
| El texto aparece en alemán en lugar del idioma elegido | Traducción vacía (reserva) o falta la clave i18n en un idioma |

---

<a id="license"></a>

## 📄 Licencia y personalización

La comprobación de licencia y la personalización para clientes (colores, logotipo, textos) se gestionan en `backend/lizenz*.py` y `backend/branding.py`. Sin licencia ni configuración se aplica el diseño estándar.

**Software propietario, todos los derechos reservados.** Su uso, modificación y distribución requieren un contrato de licencia por escrito. Consulta [COPYRIGHT.txt](COPYRIGHT.txt); los componentes de terceros figuran en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<div align="center">

Copyright © 2026 Noel Joan · [GitHub](https://github.com/noeljoan)

</div>
