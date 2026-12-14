# Sprint 7: Consola y Bases de Datos

**Autor:** Sebastián Díaz
**Grupo:** 85

Este repositorio reúne las soluciones del Sprint 7, que se divide en dos bloques: análisis de registros (logs) desde la consola de Linux y consultas SQL sobre una base de datos de taxis.

---

## Contenido

- [Parte 1: Consola](#parte-1-consola)
- [Parte 2: Base de datos](#parte-2-base-de-datos)
- [Herramientas utilizadas](#herramientas-utilizadas)

---

## Parte 1: Consola

Se trabaja con los registros del servidor Apache ubicados en `~/logs/2019/12/`, con archivos de la forma `apache_2019-12-*.txt`.

### Ejercicio 1: Buscar registros por dirección IP

Se buscan todos los registros cuya IP empieza por `233.201.`:

```bash
grep -R '^233\.201\.' ~/logs/2019/12/apache_2019-12-*.txt
```

**IP encontradas:**

- `233.201.182.9`
- `233.201.188.154`

### Ejercicio 2: Filtrar errores 400 y 500

**1. Crear la estructura de directorios** (`bug1` y `events`):

```bash
mkdir -p ~/bug1/events
```

**2. Seleccionar las solicitudes con código de error 400 o 500** para el período indicado:

```bash
grep -R '^233\.' ~/logs/2019/12/apache_2019-12-*.txt | grep ' [45]00 '
```

**3. Guardar los registros en archivos separados:**

```bash
grep -R '^233\.' ~/logs/2019/12/apache_2019-12-*.txt | grep ' 400 ' > ~/bug1/events/400.txt
grep -R '^233\.' ~/logs/2019/12/apache_2019-12-*.txt | grep ' 500 ' > ~/bug1/events/500.txt
```

**4. Contar los registros de cada archivo:**

```bash
wc -l ~/bug1/events/400.txt
wc -l ~/bug1/events/500.txt
```

**Estructura resultante:**

```
~/bug1/
└── events/
    ├── 400.txt
    └── 500.txt
```

---

## Parte 2: Base de datos

Consultas SQL sobre las tablas `cabs`, `trips` y `weather_records`.

### Ejercicio 1: Número de automóviles

```sql
SELECT COUNT(DISTINCT cab_id) AS total_autos
FROM cabs;
```

### Ejercicio 2: Compañías con menos de 100 automóviles

```sql
SELECT
    company_name,
    COUNT(*) AS cnt
FROM cabs
GROUP BY company_name
HAVING COUNT(*) < 100
ORDER BY cnt DESC;
```

### Ejercicio 3: Condiciones climáticas del 5 al 6 de noviembre de 2017

Clasifica cada registro como `Bad` (si la descripción contiene "rain" o "storm") o `Good` en caso contrario.

```sql
SELECT
    ts,
    CASE
        WHEN description ILIKE '%rain%'
             OR description ILIKE '%storm%'
        THEN 'Bad'
        ELSE 'Good'
    END AS weather_conditions
FROM weather_records
WHERE ts >= '2017-11-05 00:00:00'
  AND ts <= '2017-11-06 00:00:00';
```

### Ejercicio 4: Viajes por compañía (15 y 16 de noviembre de 2017)

Cuenta los viajes de cada compañía en el período indicado, de mayor a menor.

```sql
SELECT
    c.company_name,
    COUNT(t.trip_id) AS trips_amount
FROM cabs AS c
INNER JOIN trips AS t
    ON c.cab_id = t.cab_id
WHERE t.start_ts >= '2017-11-15 00:00:00'
  AND t.start_ts < '2017-11-17 00:00:00'
GROUP BY c.company_name
ORDER BY trips_amount DESC;
```

---

## Herramientas utilizadas

| Área | Herramientas |
| --- | --- |
| Consola | Bash, `grep`, `mkdir`, `wc`, redirección (`>`) y pipes (`\|`) |
| Base de datos | SQL (PostgreSQL): `COUNT`, `GROUP BY`, `HAVING`, `CASE`, `ILIKE`, `INNER JOIN` |

---

## Notas

- Las rutas de los registros (`~/logs/2019/12/`) asumen la estructura de directorios del entorno del sprint.
- Los resultados numéricos de `wc -l` y de las consultas SQL no están incluidos aquí; se obtienen al ejecutar los comandos en el entorno correspondiente.
