# TUP13 - Nubia Solutions · PatitasVet

Sistema web de gestión veterinaria desarrollado con Django. Permite administrar dueños, mascotas, turnos, urgencias, consultas médicas e historias clínicas con control de acceso por roles.

### Integrantes
* **Castro Sánchez, Liliana** (37099) — `sanchezlylyana`
* **Gronda, Anabella** (36718) — `AnaGronda`
* **Monlezún, Neilen** (36734) — `NeilenC`
* **Zoppoli, Luciano** (37105) — `luchozoppo`

---

## Instalación rápida

Requisitos: **Python 3.12+** y **Git**.

```powershell
# 1. Clonar e ingresar al proyecto
git clone <URL-DEL-REPO>
cd 05-programacion-2/PROYECTOS/VETERINARIA

# 2. Crear y activar entorno virtual
python -m venv venv
venv\Scripts\activate

# 3. Instalar dependencias y preparar base de datos
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser

# 4. (Opcional) Cargar datos iniciales de prueba y levantar servidor
python manage.py cargar_veterinarios
python manage.py cargar_duenios_mascotas
python manage.py runserver
```

Abrir en el navegador: `http://127.0.0.1:8000/`

---

## Roles y permisos

| Rol | Alta y acceso | Qué puede hacer en el sistema | Panel `/admin/` |
| :--- | :--- | :--- | :---: |
| **Dueño** (`PersonaFisica`) | Se carga en **Dueños** y se habilita su portal desde `/admin/` | Ver sus mascotas, historia clínica, reservar y cancelar sus turnos pendientes | ❌ No |
| **Personal — Veterinario** (`is_staff` + `veterinario`) | Se carga directo desde **Veterinarios** (crea su usuario automáticamente) | Gestión operativa de la clínica, agenda, atención de consultas del día, vacunas/tratamientos e historias clínicas | ❌ No |
| **Personal — Recepción** (`is_staff`) | Se crea desde `/admin/` > **Usuarios** marcando *Es staff* | Gestión de dueños, mascotas, especies/razas, turnos, agenda semanal y registro de urgencias | ❌ No |
| **Superusuario** (`is_superuser`) | Por consola (`createsuperuser`) | Acceso total al sistema web y administración completa de usuarios y catálogos | ✅ Sí |

Se inicia sesión con el **DNI** (o nombre de usuario para cuentas de administración). Las cuentas generadas desde la veterinaria exigen el cambio de contraseña en el primer ingreso.

---

## Funcionalidades principales

* **Dueños y Mascotas:** Gestión de personas físicas (con acceso al portal) y jurídicas (instituciones/refugios como responsables principales), co-titularidad de mascotas, suspensión de clientes y catálogo de especies y razas.
* **Turnos y Urgencias:** Agenda horaria de lunes a sábado en bloques fijos (al cancelar un turno pendiente, su horario vuelve a quedar libre), filtro por estado y urgencias, y registro inmediato de urgencias fuera de grilla.
* **Consultas e Historia Clínica:** Carga de diagnósticos, importes, vacunas aplicadas (con alerta de refuerzos próximos a vencer), tratamientos y consulta directa de la historia clínica de la mascota.

---

## Estructura del proyecto

* `config/`: Configuración general, rutas principales e inicio por rol.
* `accesos/`: Autenticación, cambio obligatorio de clave y control de permisos.
* `duenios/` y `mascotas/`: Gestión de clientes, especies, razas y mascotas.
* `veterinarios/`: Gestión de profesionales matriculados y carga inicial desde CSV.
* `turnos/`: Agenda horaria, reservas, cancelaciones y registro de urgencias.
* `consultas/`: Registro clínico de atenciones, vacunas, tratamientos y vencimientos.
* `portal/`: Ficha e historia clínica de mascotas.

## Tests

```powershell
python manage.py test
```
