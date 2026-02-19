# Proyecto Maratón Lacava 10K 🏃‍♂️🏃‍♀️

Este proyecto es una plataforma web integral diseñada para gestionar inscripciones, seguimiento en tiempo real y resultados del evento deportivo "#Caminata10K" en el estado Carabobo.

## 🚀 Características Principales

El sistema está dividido en interfaces públicas para los usuarios y un panel privado para la gestión del evento:

### 1. Interfaz Pública (Participantes)
* **Inscripciones (`index.html`):** Formulario intuitivo donde los corredores pueden registrarse ingresando su Cédula, Nombre y Apellido, Municipio (mediante un menú desplegable con opciones del estado Carabobo) y Edad.
* **Resultados en Vivo (`resultados.html`):** Pantalla de seguimiento que muestra un cronómetro global en tiempo real y una tabla de posiciones dinámica. Calcula y actualiza la distancia recorrida (KM), el tiempo exacto y la posición de llegada de cada participante.

### 2. Panel Administrativo (Organizadores)
* **Autenticación (`loginadmin.html`):** Acceso seguro al panel de control mediante usuario y contraseña.
* **Control de Carrera (`admin.html`):** Dashboard central que permite al administrador:
  * Iniciar, pausar y resetear el cronómetro de la carrera.
  * Modificar la velocidad de simulación (Tiempo real x1, x10, y x100) para realizar pruebas del sistema.
  * Cargar datos de prueba automáticamente.
  * Visualizar el estado de los corredores inscritos.
* **Historial (`historial.html`):** Registro de eventos finalizados. Almacena automáticamente la fecha, hora, duración, cantidad de participantes, corredores descalificados (DQ) y el podio con el Top 3 de cada carrera.

## 🛠️ Tecnologías Utilizadas
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla).
* **Gestión de Estado:** `sessionStorage` y `localStorage` para el manejo de sesiones de administrador y persistencia de datos de corredores/carreras.
* **Iconografía:** FontAwesome.

## 👥 Autores
Desarrollado por:
* **Anibal García**
* **Angel Torres**

---
*Correr es salud. Te esperamos en la meta.*
