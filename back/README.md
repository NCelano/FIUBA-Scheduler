# Backend - FIUBA Scheduler

API REST en Flask que parsea ofertas de cursos del SIU, almacena materias,
cursos, docentes y horarios en SQLite, genera planes de cursada sin
solapamientos y recolecta feedback de modalidades.

## Instalación

1. Crear y activar un entorno virtual:
   - Windows: `python -m venv venv` y `.\venv\Scripts\activate`
   - Mac/Linux: `python -m venv venv` y `source venv/bin/activate`

2. Instalar dependencias:
```bash
pip install -r requirements.txt
```

3. **Node.js** (requerido): el parser del SIU (`siuparser.mjs`) se ejecuta
   mediante subprocess, por lo que Node debe estar en el PATH.
   Se puede verificar con `GET /api/siu/test-parser` después de levantar el server.

## Ejecutar el servidor

```bash
python app.py
```

Alternativa con Docker:
```bash
docker build -t fiuba-scheduler-back .
docker run -p 5000:5000 fiuba-scheduler-back
```

El servidor queda disponible en `http://localhost:5000`.

## Endpoints disponibles

### Generales (app.py)

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/login` | Login/registro con padrón. Body: `{"padron": "..."}` |
| GET | `/api/users` | Listar todos los usuarios |
| GET | `/api/user/<padron>` | Info de un usuario |
| DELETE | `/api/user/<padron>` | Eliminar un usuario |
| GET | `/api/stats` | Estadísticas del sistema |
| GET | `/api/health` | Estado del servidor |

### SIU (`/api/siu` — siu_routes.py)

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/siu/parse-siu` | Parsea texto del SIU y guarda en la BD. Body: `{"texto": "...", "padron": "..."}` |
| GET | `/api/siu/materias` | Todas las materias |
| GET | `/api/siu/materias/<codigo>/cursos` | Cursos de una materia. Query param opcional: `?periodo=` |
| GET | `/api/siu/cursos` | Todos los cursos. Filtros: `?periodo=`, `?materia=` |
| GET | `/api/siu/cursos/<codigo>` | Un curso por código completo (ej: `61.03-1`) |
| GET | `/api/siu/test-parser` | Verifica que Node.js esté disponible |

### Scheduler (`/api/scheduler` — scheduler_routes.py)

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/scheduler/generar-planes` | Genera planes sin solapamientos a partir de códigos de curso |
| GET | `/api/scheduler/curso/<codigo>` | Detalle de un curso para el scheduler |

#### Body de `generar-planes`

```json
{
  "cursos": ["61.03-1", "75.01-1"],
  "prioridades": {"61.03-1": 5},
  "permitir_parciales": false,
  "max_planes": 1000,
  "preferencias": {"sede": "ANY", "modalidad": "ANY"},
  "horarios_excluidos": []
}
```

- `cursos` (requerido): lista de códigos completos de curso (ej: `"61.03-1"`).
- `prioridades` (opcional): peso por curso, 5 = máxima prioridad. Default: 3.
- `permitir_parciales` (opcional): si admite planes que no incluyen todos los cursos. Default: `false`.
- `max_planes` (opcional): cantidad máxima de planes a generar. Default: 1000.
- `preferencias.sede`: `ANY` \| `PC` \| `LH`. `preferencias.modalidad`: `ANY` \| `presencial` \| `virtual`.
- `horarios_excluidos` (opcional): franjas horarias a evitar.

Los planes se ordenan por prioridad acumulada descendente y la respuesta incluye
un análisis por plan (`analisis`) y estadísticas globales (`estadisticas`).

### Feedback (`/api/feedback` — feedback_routes.py)

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/feedback/enviar` | Vota la modalidad de un curso. Body: `{"curso_codigo": "61.03-1", "modalidad": "presencial", "sede": "PC", "padron": "12345"}` |
| GET | `/api/feedback/curso/<curso_codigo>/modalidad` | Modalidad confirmada del curso |
| GET | `/api/feedback/curso/<curso_codigo>/feedbacks` | Feedbacks pendientes del curso |
| GET | `/api/feedback/todos-cursos` | Todos los cursos con sus modalidades |
