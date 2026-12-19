# pgsal

Cliente PostgreSQL en [sal](../sal) puro: protocolo v3 sobre los sockets de `std/io`, sin librerías C.

```sal
import "pgsal/pg.sal"

fn main() -> Int ! io, alloc
    c = pg_connect(&"127.0.0.1", 5432, &"postgres", &"secreto", &"mibd")
    if pg_conn_ok(c) == 0
        return 1                                   # pg_conn_error(c) dice por qué
    r = pg_query(&c, &"SELECT id, nombre FROM t")
    i = 0
    while i < r.rows()
        print_str(r.get(i, 1))
        i = i + 1
    ps = List.new[String]()
    ps.push("Ana")
    r2 = pg_query_params(&c, &"SELECT * FROM t WHERE nombre = $1", &ps)
    pg_close(c)
    0
```

`PgResult` posee sus listas y cadenas. Los accesores reciben `&PgResult` y los que devuelven texto entregan un `String` propio, independiente de la vida del resultado. No hay asas de cadenas ni liberación manual de resultados.

En SAL 0.9 se recomienda la API de métodos del resultado (`r.is_ok()`, `r.get(fila, col)`, `r.col_name(col)`, `r.command_tag()`). Las funciones `pg_*` de acceso siguen disponibles como envoltorios prestados.

## API

| Función | Qué hace |
|---|---|
| `pg_connect(host, port, user, password, db)` → `PgConn` | conecta y autentica; `pg_conn_ok`, `pg_conn_error` |
| `pg_query(c, sql)` → `PgResult` | protocolo simple (varias sentencias; devuelve la última) |
| `pg_query_params(c, sql, ps)` → `PgResult` | protocolo extendido con `$1…`; `ps` es un `&List[String]`; `pg_null()` envía NULL |
| `pg_exec(c, sql)` → `String` | sentencia sin resultado; `""` si ok, si no el error |
| `pg_ok`, `pg_error`, `pg_tag`, `pg_affected` | estado del resultado |
| `pg_rows`, `pg_cols`, `pg_col_name`, `pg_get`, `pg_get_int`, `pg_is_null` | acceso a celdas (todo llega como texto) |
| `pg_quote`, `pg_quote_ident` | escapado para el protocolo simple |
| `pg_close(c)` | envía Terminate y cierra |

Autenticación: `trust`, contraseña en claro, `md5` y `SCRAM-SHA-256`. Sin TLS, `COPY`, ni tipos binarios.

## Instalación (SAL 0.9.0)

En el proyecto consumidor, añade las dependencias directas a `Sal.toml` (SAL 0.9 no instala dependencias transitivas automáticamente):

```toml
[dependencies]
pgsal = { github = "demonodojo/pgsal", version = "0.2.0" }
salkit = { git = "https://github.com/demonodojo/salkit.git", version = "=0.2.1" }
io = { std = "io" }
```

Ejecuta `sal install`. La release de pgsal se crea desde `main` únicamente después de que pasen los tests normales y sanitizados; la versión se toma de `Sal.toml`.

## Tests

```bash
./test.sh                 # docker compose up + sal test + docker compose down -v
# o a mano:
docker compose up -d --wait && sal install && sal test
```

El CI compila SAL desde `v0.9.0`, ejecuta las pruebas normales y repite la suite con `SAL_SANITIZE=1`, ASan, LSan y UBSan. Para ejecutarlo localmente: `SAL_SANITIZE=1 ASAN_OPTIONS=detect_leaks=1 UBSAN_OPTIONS=halt_on_error=1 ./test.sh`.

El compose (`postgres:16-alpine`, puerto `127.0.0.1:55432`) crea usuarios `sal_md5`, `sal_plain`, `sal_trust` y `sal_scram` para probar cada método (`initdb/01-users.sh`).
