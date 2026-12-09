# Solución del examen práctico del 10 de diciembre de 2026 · Última completada

Este repositorio es el examen resuelto: el proyecto Listo del bundle con el botón **Última completada**, la
historia de git que pide la pregunta 2 y las evidencias reales de las preguntas 3 y 4 en
[evidencias/](evidencias/). El enunciado está en `ISIAETSII/ejercicio_practico_2026`.

```text
*   Merge branch 'ultima-completada'           (tag v1.12.0)
|\
| * Añade las evidencias de la CI y de las comprobaciones locales
| * Ejecuta la CI con Python 3.13 y 3.14 y enseña las librerías instaladas
| * Añade los tests de la ruta last_done de la API
| * Resalta la última completada y muestra u oculta el botón en tasks.js
| * Añade el botón Última completada y el resaltado de la tarea
| * Añade la ruta last_done a la API
| * Añade el servicio get_last_done_task
|/
* README con GitHub Actions en forks, MARIADB_PORT y tests/__init__.py   (último commit del bundle)
```

Después del merge van el commit con las evidencias de Docker y este guion.

## Paso 0

Las órdenes del enunciado. Los pasos 9 a 15, sin orden en el enunciado:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
flask init-db
flask seed-db
git switch -c ultima-completada
flask run
```

## Pregunta 1

**1.1** `app/features/tasks/services.py`. `list_tasks(user)` ya devuelve solo las tareas del usuario, con las
completadas al final, de la más reciente a la más antigua y, con la misma fecha, de mayor a menor `id`. Por
eso la buscada es la primera completada de esa lista.

```python
def get_last_done_task(user):
    done = [task for task in list_tasks(user) if task.done]
    return done[0] if done else None
```

**1.2** `app/features/tasks/api.py`, en el blueprint de la API, como la vista `toggle` que ya estaba, que
también responde con un error en JSON y el código 404.

```python
@tasks_api_bp.route("/last-done")  # GET /api/tasks/last-done
@login_required
def last_done():
    task = services.get_last_done_task(current_user)
    if task is None:
        return jsonify(error="No hay tareas completadas."), 404
    return jsonify(task.to_dict())
```

**1.3** `app/features/tasks/templates/tasks/index.html`. El botón va junto a Nueva tarea, los dos dentro de
un `div` con `d-flex gap-2`. `done` es el número de completadas que la vista `index` ya le pasa a la
plantilla (es el que se ve en el contador).

```html
<button id="last-done" type="button" class="btn btn-outline-success{% if not done %} d-none{% endif %}">Última completada</button>
```

Al final de `app/static/css/style.css` (si va antes de `.task-done`, el fondo gris de las completadas
tapa el resaltado):

```css
.task-last {
  background-color: #d1e7dd;
}
```

**1.4** `app/static/js/tasks.js`, dentro del `DOMContentLoaded` que ya hay. El botón se lee una vez al
principio:

```javascript
const lastDoneButton = document.getElementById("last-done");

lastDoneButton.addEventListener("click", async () => {
  const response = await fetch(`${root}/api/tasks/last-done`);
  if (response.status === 404) {
    alert("No hay tareas completadas.");
    return;
  }
  const task = await response.json();
  document.querySelectorAll(".task-last").forEach((item) => item.classList.remove("task-last"));
  const checkbox = document.querySelector(`[data-task-toggle="${task.id}"]`);
  checkbox.closest("[data-task-item]").classList.add("task-last");
  checkbox.focus();
});
```

Y al final de `updateCounters()`, que se ejecuta cada vez que se marca o desmarca una tarea:

```javascript
lastDoneButton.classList.toggle("d-none", done === 0);
```

## Pregunta 2

Un commit por cada parte (servicio, API, plantilla y CSS, JavaScript, tests y CI), todos en la rama. Con el
código, los tests, la CI y sus evidencias commiteados:

```bash
git switch main
git merge --no-ff --no-edit ultima-completada
git branch -d ultima-completada
git tag -a v1.12.0 -m "Versión 1.12.0 con el botón Última completada"
```

## Pregunta 3

**3.1** Al final de `app/features/tasks/tests/test_routes.py`, con los fixtures `logged_client` y `user`
que usan los demás tests:

```python
def test_api_last_done(logged_client, user):
    services.toggle_task(services.create_task(user, "Primera completada"))
    second = services.toggle_task(services.create_task(user, "Segunda completada"))
    services.create_task(user, "Pendiente")

    response = logged_client.get("/api/tasks/last-done")

    assert response.status_code == 200
    assert response.get_json()["id"] == second.id


def test_api_last_done_without_done_tasks(logged_client, user):
    services.create_task(user, "Pendiente")

    response = logged_client.get("/api/tasks/last-done")

    assert response.status_code == 404
    assert response.get_json() == {"error": "No hay tareas completadas."}
```

Sin la ruta, Flask también responde 404, así que el segundo test tiene que comprobar el JSON para que solo
pase con la funcionalidad hecha.

**3.2** `.github/workflows/ci.yml`: una matriz con las dos versiones, que usa `setup-python`, y el paso
`Versiones` al final del job.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.13", "3.14"]
    steps:
      # ...
      - name: Instalar Python
        uses: actions/setup-python@v6
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip
      # ...
      - name: Versiones
        run: pip list
```

**3.3** y **3.2**, con todo commiteado:

```bash
ruff check . | tee evidencias/3.3-linter.log
ruff format --check . | tee evidencias/3.3-formato.log
pytest | tee evidencias/3.3-tests.log
act push -W .github/workflows/ci.yml | tee evidencias/3.2.log
git add evidencias
git commit -m "Añade las evidencias de la CI y de las comprobaciones locales"
```

## Pregunta 4

**4.1** Los puertos salen de `WEB_PORT` y `MARIADB_PORT` del `.env`, sin tocar `docker-compose.yml`.

```bash
sed -i 's/^WEB_PORT=.*/WEB_PORT=8097/; s/^MARIADB_PORT=.*/MARIADB_PORT=3323/' .env
docker compose up -d --build
docker compose ps | tee evidencias/4.1.log
```

**4.2** `exec` entra en el contenedor que ya está en marcha.

```bash
docker compose exec web pytest app/features/auth | tee evidencias/4.2.log
```

**4.3** En http://localhost:8097, con `demo@listo.app` y `demo1234`, se crea la tarea `Completada <uvus>`.

```bash
docker compose exec db mariadb ... | tee evidencias/4.3-a.log   # COUNT 1
docker compose down
docker compose up -d
docker compose exec db mariadb ... | tee evidencias/4.3-b.log   # COUNT 1, en otro contenedor
docker compose down -v
docker compose up -d
docker compose exec db mariadb ... | tee evidencias/4.3-c.log   # COUNT 0, en otro contenedor
```

`down` borra los contenedores pero no el volumen de MariaDB, así que la tarea sigue. `down -v` borra
también el volumen y la base de datos empieza de cero.

**4.4** `--rm` borra el contenedor al acabar.

```bash
docker build -t listo-completada:1.12 .
docker image ls listo-completada | tee evidencias/4.4-imagen.log
docker run --rm listo-completada:1.12 pytest | tee evidencias/4.4-tests.log
docker ps -a | tee evidencias/4.4-contenedores.log
git add evidencias
git commit -m "Añade las evidencias de Docker"
```

## Entrega

```bash
cd ~/Escritorio
tar -cf examen_isia_<uvus>.tar --exclude=.venv examen_isia_<uvus>
tar -tf examen_isia_<uvus>.tar | grep -E '/evidencias/$|\.git/HEAD$'
```
