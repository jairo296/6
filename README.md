# Biblioteca personal (Flask + KeyDB)

## Estructura
```
app.py            rutas y lógica de datos
config.py         configuración (lee .env) y estados de lectura
templates/        vistas Jinja2 (base, index, form, error)
static/style.css  estilos
.env.example      plantilla de credenciales
requirements.txt  dependencias
```

## Ejecución
```bash
# 1. KeyDB en marcha (ejemplo con Docker)
docker run -d --name keydb -p 6379:6379 eqalpha/keydb

# 2. Entorno y dependencias
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env

# 3. Iniciar la app
python app.py        # http://127.0.0.1:5000
```

## Modelo de datos en KeyDB
- `libro:<uuid>`: hash con `titulo`, `autor`, `genero`, `estado`.
- `libros:ids`: set con los ids, usado como índice para listar y buscar.
