# Carcasa para Fuente de Alimentación Industrial / Laboratorio

Diseño, modelado CAD y prototipado físico de un gabinete técnico para fuente de voltaje, desarrollado a partir del levantamiento de componentes mecánicos y electrónicos reales. El diseño prioriza la ergonomía, la resistencia estructural y la gestión térmica activa.

## 🛠️ Especificaciones Técnicas y Requisitos
* **Software de Diseño:** Fusion 360 / SolidWorks
* **Método de Manufactura:** Impresión 3D (FDM) optimizada para evitar soportes innecesarios.
* **Fijaciones mecánicas:** Integración de tornillería estándar (M3/M4) mediante tolerancias precisas en el modelo CAD.

## 💡 Soluciones de Diseño Aplicadas

### 1. Gestión Térmica (Flujo de Aire)
Dado que el sistema electrónico disipa calor bajo carga, se diseñaron rejillas de ventilación estratégicas basadas en la posición del hardware real. Se optimizó la geometría para permitir un flujo de aire constante y prevenir el sobrecalentamiento sin comprometer la rigidez de la estructura.

### 2. Ajuste y Tolerancias (Ajuste Físico)
Se realizó un levantamiento dimensional del hardware electrónico (PCB, transformador, conectores y bornes). El modelo CAD incluye las tolerancias geométricas necesarias para asegurar un ensamble preciso por piezas ("snap-fits" y torres de atornillado), evitando holguras tras la manufactura aditiva.

## 📂 Estructura del Repositorio
* `/CAD`: Archivos maestros en formato universal `.STEP` y listos para impresión en `.STL`.

---
*Proyecto desarrollado como estudiante de Ingeniería Robótica (CUCEI).*
