# Plan de trabajo, de inicio a fin

Seguilo en orden y tildá cada paso: cambiá `[ ]` por `[x]`. La explicación de cada tema está en el [README](README.md); acá está **qué hacer y cuándo**.

Los ejemplos son del clon de WhatsApp. Si tu tema es otro, cambiá "contacto" y "mensaje" por lo tuyo.

**Tres reglas**
1. No pases de etapa si la anterior no funciona.
2. Al cerrar cada etapa, hacé un commit, subilo y mirá la página publicada, no solo la de tu compu.
3. Si usás IA, pedile una etapa por vez y que te explique lo que hizo. Con Claude Code, podés usar el agente `analista` al empezar cada etapa y el `revisor` al cerrarla.

## Calendario sugerido

La entrega abre el **6 de enero** y cierra el **13 de enero de 2027 a las 23:59**. Buscá tu fila según cuándo empezás:

| Etapa | Empiezo el 2/1 | Empiezo el 6/1 | Empiezo el 10/1 |
|---|---|---|---|
| Antes de programar y 0. Base | 2/1 | 6/1 | 10/1 |
| 1. Lista | 3/1 | 7/1 | 10/1 |
| 2. Rutas | 4/1 | 7/1 | 11/1 |
| 3. Contexto | 5/1 | 8/1 | 11/1 |
| 4. Formulario | 6/1 | 9/1 | 12/1 |
| 5. Función propia | 7/1 | 10/1 | No la hagas |
| 6. Diseño | 8/1 | 10 y 11/1 | 12 y 13/1 |
| 7. Entrega | 9/1 | 12/1 | 13/1, temprano |

Es orientativo: depende de cuánto tiempo tengas por día. Llevá tus dudas a la clase del **4 de enero**.

---

## Antes de programar

- [ ] Leí la [consigna](README.md#1-qué-pide-la-consigna) y [qué baja la nota](README.md#2-qué-baja-la-nota-o-desaprueba).
- [ ] Vi la explicación de la consigna (C27 0:06:49 a 0:50).
- [ ] Si hago WhatsApp, vi la explicación del profe (C25 2:09:43 a 2:24).
- [ ] Elegí el tema y completé esta frase: "Hay una lista de ___. Cuando toco uno, entro a su detalle. Ahí puedo agregar ___ con un formulario".
- [ ] Elegí una página conocida como guía para el diseño.
- [ ] Dibujé en papel las pantallas, en celular y en computadora, y marqué los componentes.
- [ ] Tengo cuenta de GitHub, y Node y Git instalados. Se comprueba con `node -v` y `git --version`.

---

## Etapa 0. Base

**Objetivo:** tener la página publicada antes de escribir código propio.

### 1. Crear el proyecto

- [ ] Elegí React y JavaScript cuando pregunte.

```bash
npm create vite@latest mi-tp-final
cd mi-tp-final
npm install
npm install react-router react-icons
```

### 2. Poner esta guía en tu proyecto, sin que se suba

Tener la guía en la carpeta raíz sirve para consultarla y para que la IA pueda leerla. **Pero no tiene que terminar en tu repositorio:** el profe pide que sea exclusivo del trabajo.

- [ ] **Primero, el `.gitignore`.** Es la lista de lo que Git no sube. Vite ya lo crea en la raíz: abrilo y agregá esto al final, sin borrar lo que tiene.

```gitignore
# Guía y archivos de ayuda: no son parte del trabajo
guia-de-ayuda-companeros-tpf*/
.claude/
CLAUDE.md
AGENTS.md
```

- [ ] **Después, la guía.** Descargala desde GitHub con **Code > Download ZIP** y descomprimila en la raíz de tu proyecto. También podés clonarla ahí con `git clone https://github.com/tomasrisso91-source/guia-de-ayuda-companeros-tpf.git`. El `*` hace que funcione aunque la carpeta termine en `-main`, como en el ZIP.
- [ ] Si tu IA trabaja dentro de la carpeta, copiá `INSTRUCCIONES_PARA_IA.md` a la raíz con el nombre `CLAUDE.md` o `AGENTS.md`, y completá tus datos ahí.
- [ ] Si uso Claude Code, copié también la carpeta `.claude` a la raíz ([para qué sirve](README.md#10-skills-y-agentes-para-claude-code)).

Tiene que quedar así:

```text
mi-tp-final/
├── guia-de-ayuda-companeros-tpf/   ← no se sube
├── .claude/                        ← no se sube (solo si usás Claude Code)
├── CLAUDE.md o AGENTS.md           ← no se sube
├── node_modules/                   ← no se sube
├── .gitignore
├── index.html
├── package.json
└── src/
```

### 3. Preparar la publicación

- [ ] Creé `vercel.json` en la raíz, con **c**. Evita el error 404 al recargar (C26 0:40 a 0:44).

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/" }]
}
```

- [ ] En `index.html` puse `<html lang="es">` y cambié el `<title>`.
- [ ] `npm run dev` muestra la página.

### 4. Subir a GitHub

- [ ] Creé en GitHub un repositorio nuevo, vacío y **público**.
- [ ] Preparé los archivos, **sin hacer el commit todavía**:

```bash
git init
git add .
git status
```

- [ ] **Control:** en la lista de `git status` **no** aparecen `guia-de-ayuda-companeros-tpf`, `.claude`, `CLAUDE.md`, `AGENTS.md` ni `node_modules`. Si aparece alguno, mirá [cómo sacarlo](#si-la-guía-se-coló).
- [ ] Lo subí:

```bash
git commit -m "Crear la base del proyecto"
git branch -M main
git remote add origin LA_DIRECCION_DE_TU_REPO
git push -u origin main
```

- [ ] En la web de GitHub se ven `index.html` y `package.json`, y no está la guía.

### 5. Publicar en Vercel

- [ ] Entré a [vercel.com](https://vercel.com) con GitHub, importé el repositorio y toqué **Deploy** (C27 1:07 a 1:20).
- [ ] Copié el link de **Domains** y lo abrí en incógnito.

**Está lista cuando** el link de Domains abre en incógnito. Desde ahora, cada `git push` actualiza la página.

### Si la guía se coló

Agregá las líneas del paso 2 al `.gitignore`, guardalo y ejecutá esto. Saca la carpeta de Git, pero **no la borra de tu compu**:

```bash
git rm -r -f --cached guia-de-ayuda-companeros-tpf
git add .
git status
```

- Si la carpeta termina en `-main`, escribí ese nombre.
- Para la carpeta de Claude: `git rm -r -f --cached .claude`.
- Para los archivos sueltos es igual: `git rm -f --cached CLAUDE.md`.
- Si ya la habías subido, hacé después `git commit -m "Sacar la guía del repositorio"` y `git push`. Deja de verse en el proyecto, aunque queda en el historial de commits.

---

## Etapa 1. Lista

**Objetivo:** ver todos los contactos en pantalla. **Repasar:** componentes y props (C21 0:14 a 0:51), tarjeta de contacto (C21 1:20 a 1:31).

- [ ] Creé las [carpetas](README.md#organización-de-carpetas) dentro de `src` y saqué lo que trae la plantilla y no uso.
- [ ] Creé `src/data/contactos.js` con 4 o 5 contactos inventados, y alguno sin mensajes.
- [ ] Creé `ContactItem`, que recibe un contacto por props.
- [ ] Creé `ContactList`, que recorre los contactos y usa `ContactItem` con su `key`.
- [ ] Creé `Sidebar`, que contiene la lista.
- [ ] El último mensaje se calcula a partir de `mensajes`.
- [ ] Commit y push.

**Está lista cuando** se ven todos, y el que no tiene mensajes no rompe nada.

**Tenés que poder explicar:** por qué separaste `ContactItem` de `ContactList`, y qué recibe por props.

---

## Etapa 2. Rutas

**Objetivo:** que cada contacto tenga su dirección. **Repasar:** rutas y `useParams` (C25 0:39 a 1:50).

- [ ] Puse `BrowserRouter` en `main.jsx`.
- [ ] Creé `HomeScreen`, `ContactDetailScreen` y `NotFoundScreen`.
- [ ] Definí en `App.jsx` las rutas `/`, `/contacto/:contacto_id` y `*`.
- [ ] Cada `ContactItem` lleva a su detalle con `Link`.
- [ ] El detalle lee el `id` con `useParams` y muestra el nombre y los mensajes.
- [ ] Si el contacto no existe, muestra un aviso y un link para volver.
- [ ] Commit y push.

**Está lista cuando**, en la página **publicada**, recargás `/contacto/1` sin error, y `/contacto/999` y `/cualquiercosa` muestran un aviso.

**Tenés que poder explicar:** de dónde sale el `1` y por qué hay que convertirlo a número.

---

## Etapa 3. Contexto

**Objetivo:** que todos los componentes lean los mismos datos. Es la etapa más difícil: hacela sin apuro. **Repasar:** estados (C22 0:13 a 0:27), hook propio (C23 1:24), contexto global (C26 1:24 a 1:35) y por ruta (C27 1:44 a 1:50).

- [ ] Creé el hook `useContacts`, con el estado y la función `buscarContactoPorId`.
- [ ] Creé `ContactsContext`, con su `Provider`.
- [ ] Envolví `App` con el `Provider` en `main.jsx`.
- [ ] Probé con un `console.log` que el `Provider` se ejecuta, y después lo borré.
- [ ] `ContactList` lee los contactos con `useContext`.
- [ ] Creé `ContactDetailContext`, con `useParams` y `Outlet`, y envolví la ruta del detalle.
- [ ] El detalle lee el contacto de ese contexto.
- [ ] Ningún componente importa `contactos.js` directo: solo el hook.
- [ ] Commit y push.

**Está lista cuando** todo se ve igual que antes, pero los datos vienen del contexto.

**Tenés que poder explicar:** qué problema resuelve el contexto, y qué hacen `createContext`, `Provider` y `useContext`.

---

## Etapa 4. Formulario

**Objetivo:** enviar mensajes. **Repasar:** formularios (C24 0:20 a 0:26 y 2:13 a 2:32).

- [ ] Agregué `agregarMensaje(contacto_id, texto)` al hook, copiando la lista, el contacto y sus mensajes.
- [ ] Separé `MessagesList` y `Message` en componentes.
- [ ] Creé `SendMessageForm`, con su `label` y su estado.
- [ ] No acepta mensajes vacíos ni con solo espacios.
- [ ] Después de enviar, el campo queda vacío.
- [ ] Los mensajes míos se distinguen de los del contacto.
- [ ] Commit y push.

**Está lista cuando** enviás un mensaje y aparece en la conversación **y** como último mensaje en la lista.

**Tenés que poder explicar:** todo lo que pasa desde que tocás "Enviar" hasta que se ve el mensaje.

> **Hasta acá está cubierta la parte de React de la consigna.** Si te queda poco tiempo, saltá a la etapa 6.

---

## Etapa 5. Tu función propia

**Objetivo:** que el proyecto sea tuyo. Elegí **una**:

- [ ] Buscador de contactos en la dirección, con `useSearchParams`. Es la más recomendable: cubre la otra lectura de "parámetros de búsqueda".
- [ ] Borrar un mensaje.
- [ ] Página de perfil del contacto, en `/contacto/1/perfil`.
- [ ] Formulario para crear un contacto.

Después:

- [ ] La probé con casos raros: vacío, sin resultados, texto larguísimo.
- [ ] Commit y push.

**Está lista cuando** funciona y la podés explicar sin leer el código.

---

## Etapa 6. Diseño

**Objetivo:** que se vea bien de 320 a 2000px. **No la saltees:** es donde más puntos se pierden sin darse cuenta. **Repasar:** Flexbox (C7 0:27), media queries (C8 1:22:39) y [las dos columnas](README.md#las-dos-columnas-en-css).

- [ ] Armé las dos columnas en computadora.
- [ ] En el celular se ve una sola por vez, con un botón para volver.
- [ ] Solo los mensajes tienen scroll: el formulario queda siempre a la vista.
- [ ] Probé en 320, 375, 768, 1024, 1440 y 2000px, sin scroll horizontal.
- [ ] Mandé un mensaje de 150 letras sin espacios y no se rompió nada.
- [ ] Revisé el contraste de los textos y los íconos con el inspector.
- [ ] Las imágenes tienen `alt` y los botones de solo ícono, `aria-label`.
- [ ] No hay botones que no hagan nada.
- [ ] Commit y push.

**Está lista cuando** pasa las partes de Responsive y Accesibilidad de la [lista de control](README.md#9-lista-de-control-antes-de-entregar).

---

## Etapa 7. Entrega

- [ ] `npm run build` termina sin errores.
- [ ] Escribí el README de mi proyecto con el [modelo](README.md#modelo-de-readme-para-tu-proyecto), y conté las dificultades con mis palabras.
- [ ] Borré los `console.log` y el código que no se usa.
- [ ] Hice el último commit y push, y Vercel terminó de publicar.
- [ ] Pasé la [lista de control](README.md#9-lista-de-control-antes-de-entregar) completa **en la página publicada**.
- [ ] En GitHub no están la guía, `.claude`, `CLAUDE.md`, `AGENTS.md` ni `node_modules`.
- [ ] Un compañero abrió los dos links desde su celular.
- [ ] Pegué en el campus el link del repositorio y el de **Domains**.
- [ ] Reviso el campus y el mail hasta que esté la nota, por si el profe pide un arreglo (C27 0:41:56).

---

## Si te trabás

1. Leé el error completo en la consola (F12) o en la terminal: suele decir el archivo y la línea.
2. Buscalo en [errores frecuentes](README.md#8-errores-frecuentes-y-cómo-resolverlos).
3. Mirá el minuto de la clase en el [mapa de temas](README.md#6-en-qué-clase-está-cada-tema).
4. Preguntale a la IA qué significa **antes** de pedirle que lo arregle.
5. Si nada funciona, volvé al último commit que andaba y avanzá en pasos más chicos. Por eso conviene hacer un commit por etapa.
