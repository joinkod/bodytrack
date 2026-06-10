# BodyTrack — Contexto del Proyecto

## ¿Qué es esto?
Aplicación personal de seguimiento de salud y composición corporal para **Davo**, distribuidor
independiente de Herbalife con rango de Mayorista/Supervisor. El objetivo es retomar un buen
estado de salud después de un período de descuido, registrando de manera consistente todas las
variables relevantes que entrega la báscula Xiaomi.

## Stack
- React 18 + Vite 5
- recharts (gráficas)
- lucide-react (iconos)
- localStorage (persistencia local)
- Despliegue previsto: Vercel / Netlify

## Dispositivo de medición
**Xiaomi Mi Body Composition Scale 2** — báscula con bioimpedancia eléctrica.

| Campo             | Key en código     | Unidad |
|-------------------|-------------------|--------|
| Peso              | `weight`          | kg     |
| IMC               | `bmi`             | —      |
| Grasa corporal    | `bodyFat`         | %      |
| Masa muscular     | `muscleMass`      | kg     |
| Masa ósea         | `boneMass`        | kg     |
| Agua corporal     | `waterPercent`    | %      |
| Grasa visceral    | `visceralFat`     | nivel  |
| TMB               | `bmr`             | kcal   |
| Edad metabólica   | `bodyAge`         | años   |
| Proteína          | `protein`         | %      |

## Estructura de datos

### Measurement
```json
{
  "id": 1749500000000,
  "date": "2026-06-10",
  "weight": 86.8,
  "bmi": 27.3,
  "bodyFat": 27.8,
  "muscleMass": 61.5,
  "boneMass": 3.3,
  "waterPercent": 52.8,
  "visceralFat": 11,
  "bmr": 1862,
  "bodyAge": 38,
  "protein": 18.1,
  "notes": ""
}
```

### DietLog
```json
{
  "id": 1749500000000,
  "date": "2026-06-10",
  "water": 2.5,
  "meals": [
    { "type": "Desayuno", "description": "Shake F1 Vainilla", "calories": 220 }
  ],
  "supplements": ["F1 Vainilla", "F3 Proteína", "Té"],
  "totalCalories": 1800
}
```

### Profile
```json
{ "name": "Davo", "height": 172, "age": 35 }
```

### Goals
```json
{
  "targetWeight": 78,
  "targetBodyFat": 20,
  "targetDate": "2026-12-31",
  "dailyCalories": 1800,
  "dailyWater": 2.5
}
```

## Estructura de archivos
```
src/
├── App.jsx                  ← Root: estado global + navegación
├── main.jsx
├── index.css
├── lib/
│   ├── constants.js         ← SCALE_FIELDS, MEAL_TYPES, INITIAL_STATE
│   └── utils.js             ← fmtDate, toNum, last, clamp, delta
├── hooks/
│   └── useStorage.js        ← localStorage hook
└── components/
    ├── shared.jsx            ← Modal, Tag, EmptyState, SectionLabel, card styles
    ├── Dashboard.jsx
    ├── Mediciones.jsx
    ├── MedicionForm.jsx
    ├── Dieta.jsx
    ├── DietaForm.jsx
    ├── Progreso.jsx
    └── Metas.jsx
```

## Paleta de colores
| Rol               | Hex       |
|-------------------|-----------|
| Fondo             | `#090e1c` |
| Acento principal  | `#f97316` |
| Verde (positivo)  | `#22c55e` |
| Rojo (negativo)   | `#f87171` |
| Azul agua         | `#38bdf8` |
| Morado grasa      | `#818cf8` |
| Texto             | `#f1f5f9` |
| Texto secundario  | `#64748b` |

## Estado actual

### Completado
- [x] Scaffold del proyecto (Vite + React)
- [x] Persistencia en localStorage via `useStorage` hook
- [x] Dashboard: resumen última medición + barra de progreso
- [x] Mediciones: registro con todos los campos de la Xiaomi
- [x] Dieta: log diario con 5 tiempos de comida + suplementos Herbalife
- [x] Progreso: gráficas de peso y composición corporal (recharts)
- [x] Metas: configuración de perfil y objetivos

### Pendiente / roadmap
- [ ] Eliminar mediciones y registros de dieta
- [ ] Exportar datos a CSV
- [ ] Foto de progreso (comparativa antes/después)
- [ ] Gráficas históricas más detalladas por métrica
- [ ] Alertas/recordatorios de registro
- [ ] Modo PWA (instalar en móvil como app)
- [ ] Sync en la nube (Supabase o Firebase)
- [ ] Integración Bluetooth con la báscula (futuro)

## Convenciones de código
- Componentes funcionales con hooks
- Nombres en **español** para variables de dominio (`peso`, `medicion`, `dieta`)
- Nombres en **inglés** para variables técnicas (`handleSubmit`, `isLoading`)
- Un componente por archivo
- Estilos en objetos JS inline (sin CSS modules por ahora)

---

## 🤖 Instrucciones para Claude Code

> **Leer estas instrucciones al inicio de cada sesión antes de hacer cualquier cambio.**

### Workflow obligatorio después de cada conjunto de cambios

**Paso 1 — Actualizar este archivo:**
- Pasar a `[x]` cualquier ítem del roadmap que se haya completado
- Agregar nuevos ítems si se crearon funcionalidades no listadas
- Actualizar la tabla de archivos si se agregaron o renombraron componentes
- Registrar el cambio en el historial (ver abajo)

**Paso 2 — Commit y push:**
```bash
git add .
git commit -m "tipo(scope): descripción corta"
git push
```

Tipos: `feat` · `fix` · `refactor` · `style` · `docs` · `chore`

Ejemplos:
```
feat(mediciones): agregar campo de foto a la medición
fix(progreso): corregir escala del eje Y en gráfica de grasa
docs(context): actualizar roadmap
```

---

## Historial de cambios

| Fecha      | Commit type | Descripción                         |
|------------|-------------|-------------------------------------|
| 2026-06-10 | chore       | Scaffold inicial del proyecto       |
