# Guía para el TP Final de Frontend (UTN)

Guía hecha por un alumno para los compañeros de la cursada (turno tarde, lunes y miércoles). Junta la consigna, lo que el profe aclaró en clase, en qué minuto se explicó cada tema y un plan para hacer el trabajo.

**No es material oficial.** Si algo no coincide con el campus o con lo que diga el profe, vale lo que diga el profe.

| | |
|---|---|
| **Abre la entrega** | miércoles 6 de enero de 2027, 00:00 |
| **Cierra la entrega** | miércoles 13 de enero de 2027, 23:59 |
| **Se entregan dos links** | el repositorio público de GitHub y la página publicada |

Las referencias como (C27 0:10:51) indican la clase y el momento del video. Pueden estar corridas unos segundos.

## Por dónde empezar

1. Leé [qué pide la consigna](#1-qué-pide-la-consigna) y [qué baja la nota](#2-qué-baja-la-nota-o-desaprueba).
2. Elegí el tema. Si dudás, hacé el [clon de WhatsApp](#4-el-proyecto-que-recomienda-el-profe-clon-de-whatsapp-web) que recomienda el profe.
3. Seguí el [PLAN_DE_TRABAJO.md](PLAN_DE_TRABAJO.md), que te lleva paso a paso de cero a la entrega.
4. Si usás IA, pegale primero [INSTRUCCIONES_PARA_IA.md](INSTRUCCIONES_PARA_IA.md), con tus datos completados.
5. Si usás Claude Code, copiá también las [skills y los agentes](#10-skills-y-agentes-para-claude-code).
6. Antes de entregar, pasá la [lista de control](#9-lista-de-control-antes-de-entregar).

> **Si ponés esta guía dentro de tu proyecto, agregala antes al `.gitignore`**, para no subirla con tu trabajo. Está explicado en la [etapa 0 del plan](PLAN_DE_TRABAJO.md#2-poner-esta-guía-en-tu-proyecto-sin-que-se-suba).

**Contenido:** [1. Consigna](#1-qué-pide-la-consigna) · [2. Qué baja la nota](#2-qué-baja-la-nota-o-desaprueba) · [3. Elegir el tema](#3-elegir-el-tema) · [4. Clon de WhatsApp](#4-el-proyecto-que-recomienda-el-profe-clon-de-whatsapp-web) · [5. Ejemplo de código](#5-las-piezas-de-react-con-un-ejemplo-completo) · [6. Mapa de clases](#6-en-qué-clase-está-cada-tema) · [7. Etapas](#7-plan-de-trabajo-por-etapas) · [8. Errores frecuentes](#8-errores-frecuentes-y-cómo-resolverlos) · [9. Lista de control](#9-lista-de-control-antes-de-entregar) · [10. Skills y agentes](#10-skills-y-agentes-para-claude-code)

---

## 1. Qué pide la consigna

El tema es libre. Si la página cumple estos puntos, se aprueba (C27 0:06:49).

| Requisito | Qué aclaró el profe | Lo mínimo para cumplirlo |
|---|---|---|
| Página publicada en Vercel u otro hosting | Hay que entregar el link que dice **Domains** (C27 0:09:43) | Que abra en una ventana de incógnito |
| Código en GitHub | Repositorio **público** (C27 0:15) y solo con este proyecto (C25 2:27:36) | Un repo nuevo para el TP |
| `README.md` (opcional) | Le interesa leer las dificultades que tuviste (C27 0:16:20) | Tema, librerías y dificultades |
| Responsive de 320 a 2000px | Prueba los dos extremos (C27 0:18:59) | Que no se corte ni se desborde nada |
| Estilos accesibles | Mira el contraste con el inspector de Chrome, también en los íconos (C27 0:20 a 0:25) | Tilde verde de contraste en los textos |
| Hecho en React | Desaprobó trabajos muy buenos por no estar en React (C27 0:26) | React con Vite, como en clase |
| Estados | Puede ser algo simple: un contador, un formulario, una lista (C27 0:28:15) | Un `useState` que cambie algo en pantalla |
| Contextos | Puede ser global o por ruta (C27 0:28) | Un contexto con los datos principales |
| Rutas con react-router | (C27 0:29) | `Routes` y `Route` |
| Al menos un formulario | De cualquier cantidad de campos. No exige que sea controlado (C27 0:31) | El campo para escribir un mensaje alcanza |
| Componentes | Mira que haya unos 5 o 6 en la carpeta (C27 0:36 a 0:39) | Uno por cada parte de la pantalla |
| Al menos 2 páginas y "parámetros de búsqueda" en una | Sus ejemplos son "contacto 1, contacto 2" (C27 0:29) | `/contacto/:contacto_id` con `useParams` |
| Se pueden usar diseños que ya existen | Lo recomienda mucho (C27 0:31 a 0:36) | Elegí una página conocida como guía |

**Ojo con el nombre "parámetros de búsqueda".** El profe llama así a lo que devuelve `useParams`, es decir, el `1` de `/contacto/1` (C25 1:49:57). En la documentación de react-router, los "search params" son otra cosa: `/?buscar=pepe`, que se lee con `useSearchParams`. Con `useParams` hacés lo que él mostró. Si además agregás un buscador con `useSearchParams`, cumplís con las dos lecturas. Está en el [ejemplo](#paso-6-la-pantalla-principal-y-el-buscador).

**No se evalúa** el consumo de APIs (C23 2:50:39). Los datos pueden ir en un archivo fijo.

---

## 2. Qué baja la nota o desaprueba

### Puede desaprobar
- **Entregar mal el link de Vercel.** Hay tres direcciones y solo sirve la de **Domains**. La de *Deployment* y la del panel de Vercel piden permiso para entrar (C27 0:09:43 a 0:13).
- **Repositorio privado**, o no entregar el link del repo.
- **Todo el código en `App.jsx`.** Suele pasar cuando lo hace una IA y nadie le pidió componentes (C27 0:36:43).
- **No usar React.**

### Baja puntos
- **Que se rompa cerca de los 2000px.** Muchos prueban solo el celular y su notebook (C27 0:39:50).
- **Scroll horizontal.** En la clase de maquetación dijo que baja de 1 a 2 puntos, según cuánto tape (C10 1:54:13). Lo dijo por el trabajo intermedio.
- **Un texto muy largo que estira la página** (C25 2:24:08). Es una prueba que hace.
- **Poco contraste** en textos o íconos (C27 0:22:04).
- **Error 404 al recargar** una página interna. También lo prueba (C25 2:24:08).

En el trabajo intermedio también miró etiquetas semánticas, orden del código, y que no hubiera CSS en línea ni selectores por `id` (C11 0:29:37). La consigna del final no lo menciona, pero conviene mantenerlo.

### Sobre usar IA
Se puede usar todo lo que quieras, pero **"lo hizo la IA" no es excusa**: el responsable del error sos vos (C27 0:42:26 y 0:47:50). Su consejo es aprender los conceptos sin IA y usarla para resolver (C27 0:42:55).

---

## 3. Elegir el tema

| Tu situación | Qué te conviene |
|---|---|
| Venís atrasado o te cuesta React | **Clon de WhatsApp.** Es lo que se vino practicando, y es el consejo del profe (C27 0:06:49) |
| Querés otro tema, pero no diseñar de cero | Una versión simple de una página conocida: Discord, Spotify, Facebook o Mercado Libre (C27 0:33:45) |
| Tenés una idea muy definida, como un negocio propio | Tu idea, mirando cómo lo resuelven otras páginas del mismo rubro (C27 0:33:45) |

El profe **no** recomienda inventar un diseño desde cero: lleva mucho tiempo y no suma nota.

### Cómo saber si tu idea sirve
Cumple con la consigna si podés completar esta frase:

> Hay una **lista de ___**. Cuando toco uno, entro a su **detalle**, que tiene su propia dirección. Ahí puedo **agregar ___** con un formulario.

| Tema | Lista | Detalle | Lo que se agrega |
|---|---|---|---|
| WhatsApp | contactos | `/contacto/1` | mensajes |
| Discord | canales | `/canal/2` | mensajes |
| Spotify | listas de reproducción | `/lista/3` | canciones |
| Facebook | publicaciones | `/publicacion/4` | comentarios |
| Barbería | barberos | `/barbero/5` | turnos |

Todos son **el mismo proyecto con distinta ropa**. Por eso esta guía sirve para cualquiera.

### Que sea tuyo
Si varios hacemos WhatsApp, cambiá al menos el nombre, los colores, los contactos y las conversaciones, y sumá **una** función propia: buscador, borrar un mensaje, página de perfil, contacto fijado. No copies el proyecto de un compañero ni de otra cursada: el profe los corrige todos.

---

## 4. El proyecto que recomienda el profe: clon de WhatsApp Web

Lo explicó con un esquema en C25 2:09:43 a 2:24. **No tiene que funcionar todo**, solo esto (C25 2:13:29):

- mostrar la lista de contactos;
- entrar a cada contacto;
- mostrar sus mensajes;
- agregar un mensaje.

### Pantallas

```text
        /                                  /contacto/1
┌───────────┬──────────────────┐   ┌───────────┬──────────────────┐
│ WhatsApp  │                  │   │ WhatsApp  │ Pepe  hoy 17:30  │ ← perfil
│           │                  │   │           ├──────────────────┤
│ Pepe      │   Todavía no     │   │ Pepe      │ Hola!            │
│ José      │   elegiste       │   │ José      │            Hola! │ ← mensajes
│ María     │   un contacto    │   │ María     ├──────────────────┤
│           │                  │   │           │ Escribí...   [>] │ ← formulario
└───────────┴──────────────────┘   └───────────┴──────────────────┘
```

**En el celular se ve una sola columna** (C25 2:16:32): en `/`, la lista; en `/contacto/1`, la conversación. Ahí hace falta un botón para volver.

### Componentes
Los nombres con * aparecen en el esquema del profe. El resto es una sugerencia.

| Componente | Qué muestra | Qué necesita |
|---|---|---|
| `Sidebar`* | La columna izquierda | Nada: contiene a los otros |
| `ContactList`* | La lista | Los contactos, del contexto |
| `ContactItem`* | Un renglón: foto, nombre, último mensaje y hora | `contacto`, por props |
| `NotContactSelected`* | El aviso de que no elegiste a nadie | Nada |
| `ContactProfile` | El encabezado de la conversación | El contacto elegido |
| `MessagesList`* | Todos los mensajes | Los mensajes del contacto elegido |
| `Message`* | Una burbuja | `mensaje`, por props |
| `SendMessageForm`* | El campo y el botón de enviar | La función para agregar, del contexto |
| `EmptyMessage` | "No hay resultados" o "Contacto no encontrado" | El texto, por props |

**Ya tenés uno empezado:** `ContactItem` es casi igual al ejercicio `ContactOption` de la clase 21 (C21 1:20 a 1:31), con el pin y los mensajes sin leer.

### Los datos
Es la forma que mostró el profe. Le agregué un `id` a cada mensaje, para usarlo como `key`:

```js
{
  id: 1,
  nombre: 'Pepe',
  ultima_conexion: 'Hoy 17:30',
  estado: 'Disponible',
  mensajes: [
    { id: 1, autor: 'YO', contenido: 'Hola!', estado: 'VISTO', fecha: 'Hoy 15:30' },
    { id: 2, autor: 'Pepe', contenido: 'Hola!', estado: 'VISTO', fecha: 'Hoy 16:30' },
  ],
}
```

El **último mensaje** que se ve en la lista no hace falta guardarlo aparte: es el último de `mensajes`. Si guardás el mismo dato en dos lugares, tarde o temprano quedan distintos.

### Los contextos
El profe explicó cómo llevar el ejemplo de usuarios al WhatsApp (C27 1:50:11):

| En la clase 27 | En tu WhatsApp | Qué hace |
|---|---|---|
| `UsersContext` | `ContactsContext`, global | Guarda la lista y la función para agregar mensajes |
| `UserDetailContext` | `ContactDetailContext`, por ruta | Lee el `id` de la dirección y busca ese contacto |

### El recorrido de un mensaje

```mermaid
flowchart TD
    A["SendMessageForm: escribís y tocás Enviar"] -->|"agregarMensaje(contacto_id, texto)"| B["ContactsContext"]
    B --> C["Se crea una lista de contactos nueva, con el mensaje agregado"]
    C --> D["MessagesList: aparece la burbuja"]
    C --> E["ContactItem: cambia el último mensaje"]
```

Este recorrido usa estados, contexto, formulario y componentes a la vez. **Si lo podés explicar, entendiste el trabajo.**

### Las dos columnas en CSS
Es la estructura que sugirió el profe: izquierda de ancho fijo, derecha con el resto, alto de toda la pantalla y scroll solo en los mensajes (C25 2:16:32 a 2:19:30).

```css
/* chat.css */
* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

.chat {
  display: flex;
  height: 100dvh; /* como 100vh, pero tiene en cuenta la barra del celular */
  max-width: 1600px; /* para que en 2000px no quede estirado */
  margin: 0 auto;
}

.chat__lista {
  width: 350px;
  flex-shrink: 0; /* que no se achique */
  overflow-y: auto;
}

.chat__conversacion {
  flex: 1;
  min-width: 0; /* sin esto, un texto largo estira la columna */
  display: flex;
  flex-direction: column;
}

.chat__mensajes {
  flex: 1;
  min-height: 0;
  overflow-y: auto; /* el scroll va solo acá */
}

.mensaje {
  max-width: 75%;
  overflow-wrap: anywhere; /* corta las palabras larguísimas */
}

/* Celular: una sola columna por vez */
@media (max-width: 768px) {
  .chat__lista {
    width: 100%;
  }

  .chat--inicio .chat__conversacion {
    display: none;
  }

  .chat--contacto .chat__lista {
    display: none;
  }
}
```

El contenedor lleva `className="chat chat--inicio"` en la pantalla `/`, y `className="chat chat--contacto"` en `/contacto/:contacto_id`.

**Cuidado con los colores de WhatsApp**, porque algunos no llegan al mínimo de contraste, que es 4,5 para texto común:

| Texto sobre fondo | Contraste | |
|---|---|---|
| Blanco sobre verde claro `#25d366` | 1,98 | ❌ |
| Blanco sobre verde oscuro `#008069` | 4,89 | ✅ |
| Gris `#667781` sobre burbuja verde `#d9fdd3` (la hora) | 4,19 | ❌ |
| Gris más oscuro `#54656f` sobre `#d9fdd3` | 5,46 | ✅ |
| Casi negro `#111b21` sobre `#d9fdd3` | 15,75 | ✅ |

---

## 5. Las piezas de React, con un ejemplo completo

El ejemplo es **a propósito de otro tema**: una biblioteca donde cada libro tiene notas. Así no copiás y pegás: lo traducís al tuyo, y en el camino lo entendés.

| Biblioteca | WhatsApp | Tu tema |
|---|---|---|
| libro | contacto | |
| nota | mensaje | |
| `/libro/1` | `/contacto/1` | |
| `agregarNota` | `agregarMensaje` | |

Es una versión mínima y sin estilos. Funciona, pero **así como está no alcanza para entregar**: le faltan diseño, responsive y más componentes.

### Antes: `import` y `export`
Cada archivo es privado hasta que exporta algo (C20 1:59 a 2:13).

| Cómo se exporta | Cómo se importa |
|---|---|
| `export default function LibroCard()` | `import LibroCard from './LibroCard'`, **sin llaves** |
| `export const LibrosContext = ...` | `import { LibrosContext } from './LibrosContext'`, **con llaves** |

`./` es "en esta misma carpeta" y `../` es "una carpeta más arriba".

### Paso 1: los datos

```js
// src/data/libros.js
export const librosIniciales = [
  {
    id: 1,
    titulo: 'Rayuela',
    autor: 'Julio Cortázar',
    notas: [{ id: 1, texto: 'Se puede leer en otro orden.' }],
  },
  {
    id: 2,
    titulo: 'Ficciones',
    autor: 'Jorge Luis Borges',
    notas: [],
  },
]
```

### Paso 2: el hook propio, con el estado y su lógica
Un **estado** es un dato que, cuando cambia, hace que React vuelva a dibujar la pantalla (C22 0:13 a 0:27). Un **hook propio** es una función que empieza con `use` y junta esa lógica, para que el componente se ocupe solo de mostrar (C23 1:24:19).

```jsx
// src/hooks/useLibros.jsx
import { useState } from 'react'
import { librosIniciales } from '../data/libros'

export default function useLibros() {
  const [libros, setLibros] = useState(librosIniciales)

  function agregarNota(libro_id, texto) {
    const librosNuevos = []

    for (const libro of libros) {
      if (libro.id === libro_id) {
        const notaNueva = { id: Date.now(), texto: texto }
        // Copia del libro, con una lista de notas nueva.
        librosNuevos.push({ ...libro, notas: [...libro.notas, notaNueva] })
      } else {
        librosNuevos.push(libro)
      }
    }

    setLibros(librosNuevos)
  }

  function buscarLibroPorId(libro_id) {
    for (const libro of libros) {
      // El id de la dirección llega como texto: '1' en lugar de 1.
      if (libro.id === Number(libro_id)) {
        return libro
      }
    }
  }

  return { libros, agregarNota, buscarLibroPorId }
}
```

**Lo más importante es la copia.** El estado no se modifica directo (C22 0:20:46): `libro.notas.push(...)` cambia el original y React puede no enterarse. Los tres puntos copian lo que había en una lista o un objeto nuevo.

### Paso 3: el contexto global
**El problema:** los libros se usan en la lista, en el detalle y en el formulario. Sin contexto habría que pasarlos por props de componente en componente, incluso por los que no los usan (C26 1:24:25).

Son tres piezas:

1. `createContext` crea el canal.
2. El `Provider` pone los datos.
3. `useContext` los lee, desde cualquier componente que esté adentro.

```jsx
// src/Context/LibrosContext.jsx
import { createContext } from 'react'
import useLibros from '../hooks/useLibros'

export const LibrosContext = createContext()

// children es todo lo que queda envuelto por el Provider.
export function LibrosContextProvider({ children }) {
  const providerValues = useLibros()

  return (
    <LibrosContext.Provider value={providerValues}>
      {children}
    </LibrosContext.Provider>
  )
}
```

Se "instala" una sola vez, en `main.jsx`:

```jsx
// src/main.jsx
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router'
import App from './App'
import { LibrosContextProvider } from './Context/LibrosContext'

createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <LibrosContextProvider>
      <App />
    </LibrosContextProvider>
  </BrowserRouter>
)
```

**Error típico:** llamar a `useLibros()` en cada componente. Cada llamada crea su propia lista, separada de las demás (C23 1:43:24). El hook se llama una vez, en el Provider, y el resto usa `useContext`.

**Para probarlo de a poco** (C27 1:39 a 1:42): primero poné un `console.log` en el Provider y fijate que aparezca. Después leé un dato desde un componente. Recién ahí seguí.

### Paso 4: el contexto por ruta
Se ejecuta solo cuando entrás a un detalle (C26 2:18:48 a 2:25). Lee el `id` de la dirección y le pide el libro al contexto global.

```jsx
// src/Context/LibroDetailContext.jsx
import { createContext, useContext } from 'react'
import { Outlet, useParams } from 'react-router'
import { LibrosContext } from './LibrosContext'

export const LibroDetailContext = createContext()

export function LibroDetailContextProvider() {
  const { libro_id } = useParams()
  const { buscarLibroPorId } = useContext(LibrosContext)

  const providerValues = { libro: buscarLibroPorId(libro_id) }

  return (
    <LibroDetailContext.Provider value={providerValues}>
      {/* Outlet: acá se dibuja la pantalla de la ruta de adentro. */}
      <Outlet />
    </LibroDetailContext.Provider>
  )
}
```

### Paso 5: las rutas

```jsx
// src/App.jsx
import { Route, Routes } from 'react-router'
import { LibroDetailContextProvider } from './Context/LibroDetailContext'
import HomeScreen from './Screens/HomeScreen/HomeScreen'
import LibroDetailScreen from './Screens/LibroDetailScreen/LibroDetailScreen'
import NotFoundScreen from './Screens/NotFoundScreen/NotFoundScreen'

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<HomeScreen />} />

      <Route element={<LibroDetailContextProvider />}>
        <Route path="/libro/:libro_id" element={<LibroDetailScreen />} />
      </Route>

      {/* El asterisco es "cualquier otra dirección". */}
      <Route path="*" element={<NotFoundScreen />} />
    </Routes>
  )
}
```

```jsx
// src/Screens/NotFoundScreen/NotFoundScreen.jsx
import { Link } from 'react-router'

export default function NotFoundScreen() {
  return (
    <main>
      <h1>Página no encontrada</h1>
      <Link to="/">Volver al inicio</Link>
    </main>
  )
}
```

Para ir de una página interna a otra se usa `Link`. Con `<a>` se recarga todo (C25 1:17 a 1:20) y **se pierde lo que agregaste al estado**.

### Paso 6: la pantalla principal y el buscador
`LibroCard` recibe el libro por **props**: datos que el padre le pasa al hijo. El hijo los lee, no los modifica (C21 0:31 a 0:51).

```jsx
// src/Components/LibroCard/LibroCard.jsx
import { Link } from 'react-router'

export default function LibroCard({ libro }) {
  return (
    <li>
      <Link to={`/libro/${libro.id}`}>{libro.titulo}</Link>
      <p>{libro.autor}</p>
      {libro.notas.length > 0 && <span>Notas: {libro.notas.length}</span>}
    </li>
  )
}
```

```jsx
// src/Screens/HomeScreen/HomeScreen.jsx
import { useContext } from 'react'
import { useSearchParams } from 'react-router'
import LibroCard from '../../Components/LibroCard/LibroCard'
import { LibrosContext } from '../../Context/LibrosContext'

export default function HomeScreen() {
  const { libros } = useContext(LibrosContext)
  const [searchParams, setSearchParams] = useSearchParams()

  // En /?buscar=rayuela, vale 'rayuela'. Si no está, queda vacío.
  const busqueda = searchParams.get('buscar') || ''

  const libros_JSX = []

  for (const libro of libros) {
    if (libro.titulo.toLowerCase().includes(busqueda.toLowerCase())) {
      libros_JSX.push(<LibroCard key={libro.id} libro={libro} />)
    }
  }

  function handleChange(event) {
    const texto = event.target.value
    // replace: no suma un paso al botón "atrás" por cada letra.
    setSearchParams(texto ? { buscar: texto } : {}, { replace: true })
  }

  return (
    <main>
      <h1>Mi biblioteca</h1>
      <label htmlFor="buscar">Buscar por título</label>
      <input id="buscar" type="search" value={busqueda} onChange={handleChange} />
      {libros_JSX.length > 0 ? <ul>{libros_JSX}</ul> : <p>No hay resultados.</p>}
    </main>
  )
}
```

La lista se arma con `for`, como en clase. También se puede con `map`: `libros.map((libro) => <LibroCard key={libro.id} libro={libro} />)`. La `key` le permite a React distinguir cada elemento (C22 1:22:35).

### Paso 7: el formulario y el detalle
Es un formulario **controlado**: lo que se ve en el campo sale del estado (C24 2:13 a 2:32).

```jsx
// src/Components/NotaForm/NotaForm.jsx
import { useContext, useState } from 'react'
import { LibrosContext } from '../../Context/LibrosContext'

export default function NotaForm({ libro_id }) {
  const { agregarNota } = useContext(LibrosContext)
  const [texto, setTexto] = useState('')
  const [error, setError] = useState('')

  function handleSubmit(event) {
    event.preventDefault() // sin esto, se recarga la página

    const textoLimpio = texto.trim() // saca los espacios de los costados

    if (textoLimpio === '') {
      setError('Escribí algo antes de guardar.')
      return
    }

    agregarNota(libro_id, textoLimpio)
    setTexto('')
    setError('')
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="nota">Nueva nota</label>
      <input
        id="nota"
        type="text"
        value={texto}
        onChange={(event) => setTexto(event.target.value)}
      />
      <button type="submit">Guardar</button>
      {error && <p role="alert">{error}</p>}
    </form>
  )
}
```

```jsx
// src/Screens/LibroDetailScreen/LibroDetailScreen.jsx
import { useContext } from 'react'
import { Link } from 'react-router'
import NotaForm from '../../Components/NotaForm/NotaForm'
import { LibroDetailContext } from '../../Context/LibroDetailContext'

export default function LibroDetailScreen() {
  // Los hooks van siempre arriba, antes de cualquier return.
  const { libro } = useContext(LibroDetailContext)

  if (!libro) {
    return (
      <main>
        <h1>Libro no encontrado</h1>
        <Link to="/">Volver al inicio</Link>
      </main>
    )
  }

  const notas_JSX = []

  for (const nota of libro.notas) {
    notas_JSX.push(<li key={nota.id}>{nota.texto}</li>)
  }

  return (
    <main>
      <Link to="/">Volver</Link>
      <h1>{libro.titulo}</h1>
      <ul>{notas_JSX}</ul>
      {/* La key hace que el formulario empiece vacío al cambiar de libro. */}
      <NotaForm key={libro.id} libro_id={libro.id} />
    </main>
  )
}
```

### Qué pasa cuando tocás "Guardar"
1. `NotaForm` revisa el texto y llama a `agregarNota`, que leyó del contexto.
2. `useLibros` arma una lista nueva y llama a `setLibros`.
3. Cambió el estado: React vuelve a dibujar los componentes que leen el contexto.
4. Aparece la nota en el detalle y, al volver al inicio, la tarjeta muestra una más.

Al recargar la página, lo agregado se pierde: está en la memoria, no en un servidor. Es normal y no te lo piden.

---

## 6. En qué clase está cada tema

| Tema | Dónde |
|---|---|
| Crear un repo y subirlo a GitHub | C2 1:35 (`git init`), 1:47 (`.gitignore`) y 2:37 (repo público) |
| Etiquetas `label` en formularios | C4 1:17 |
| Flexbox | C7 0:27 |
| Media queries y prueba de anchos en Chrome | C8 1:22:39 y 1:25:30 |
| Por qué aparece el scroll horizontal | C10 1:53:39 |
| `map` | C16 1:05 a 1:33 |
| Crear el proyecto con Vite | C20 0:36 a 0:57 |
| `import` y `export` | C20 1:59 a 2:13 |
| Componentes | C21 0:14:38 |
| Props | C21 0:31 a 0:51 |
| Mostrar algo según una condición | C21 0:54:40 |
| **Ejercicio de la tarjeta de contacto** | C21 1:20 a 1:31 |
| Una carpeta por componente | C21 2:47 |
| Estados | C22 0:13 a 0:27 |
| Lista en el estado y `key` | C22 1:18 a 1:30 |
| Hook propio | C23 1:24 a 1:31 |
| `useEffect` | C23 2:42:58 |
| Formulario y `preventDefault` | C24 0:20 a 0:26 |
| Formulario controlado | C24 2:13 a 2:32 |
| Rutas | C25 0:39 |
| Rutas con parámetro y `Link` | C25 0:56 y 1:17 |
| `useParams` y "no encontrado" | C25 1:42 a 1:50 |
| **Explicación del clon de WhatsApp** | C25 2:09:43 a 2:24 |
| Publicar en Vercel | C25 2:41 a 2:47 y C27 1:07 a 1:20 |
| `vercel.json`, para no tener 404 | C26 0:40 a 0:44 |
| Contexto global | C26 1:24 a 1:35 |
| Contexto por ruta y `Outlet` | C26 2:18 a 2:25 |
| **Explicación de la consigna** | C27 0:06:49 a 0:50 |
| Contexto de detalle, aplicado al WhatsApp | C27 1:44 a 1:50 |
| `useNavigate` | C27 2:09 |
| Íconos con `react-icons` | C27 2:40:39 |

**Código del profe:** [clases 1 a 25](https://github.com/Matu-Dev-JS/2026_UTN_PWI_TT_SEP_LUN_MIE) y [clases 26 y 27, con contextos, rutas y el esquema del WhatsApp](https://github.com/Matu-Dev-JS/2026_UTN_PWI_TT_LUN_MIE_DIC_TP_FINAL).

**Si tenés poco tiempo**, mirá en este orden: C27 desde 0:06:49, C25 desde 2:09:43, C26 desde 1:24 y C27 desde 1:44.

**Si el PDF y la clase no coinciden**, seguí la clase. Por ejemplo, el PDF de la 25 usa `react-router-dom`, y en vivo se usó `react-router`.

**Lo que falta en esta guía:** las clases posteriores a la 27 (consultas e IA) no están incluidas. Tampoco hay minutos de las clases 14 y 18, ni de la primera parte de la 5, porque no pude revisar esos videos.

---

## 7. Plan de trabajo por etapas

Este es el resumen. Los pasos, con casillas para tildar y fechas sugeridas, están en [PLAN_DE_TRABAJO.md](PLAN_DE_TRABAJO.md).

Publicá **desde el primer día**, aunque la página diga solo "Hola". Así los problemas de Vercel aparecen cuando todavía hay tiempo. No pases de etapa si la anterior no funciona.

| Etapa | Qué se hace | Está lista cuando |
|---|---|---|
| **0. Base** | Proyecto, repo, `vercel.json` y primera publicación | El link abre en incógnito |
| **1. Lista** | Datos, tarjeta y lista | Se ven todos los contactos |
| **2. Rutas** | Detalle por `id` y página 404 | Recargás `/contacto/1` en Vercel y anda |
| **3. Contexto** | Pasar los datos al contexto global y al de detalle | La lista y el detalle leen del contexto |
| **4. Formulario** | Agregar un mensaje, sin aceptar vacíos | El mensaje aparece en el chat y en la lista |
| **5. Tu función propia** | Una sola: buscador, borrar, perfil... | Anda y sabés explicarla |
| **6. Diseño** | Responsive y contraste | Pasa la [lista de control](#9-lista-de-control-antes-de-entregar) |
| **7. Entrega** | README, prueba final y los dos links | Un compañero lo abre desde su celular |

**Si llegás justo:** salteá la etapa 5, nunca la 6.

**No entregues el último día.** Entre el 6 y el 13, el profe a veces avisa por el campus o por mail para que hagas un arreglo chico antes de cerrar la nota (C27 0:41:56). Entregá temprano y revisá los mensajes.

### Organización de carpetas

```text
src/
├── Components/     una carpeta por componente, con su .jsx y su .css
├── Screens/        una carpeta por pantalla
├── Context/        los contextos
├── hooks/          los hooks propios
├── data/           los datos fijos
├── utils/          funciones comunes, como validaciones
├── App.jsx         las rutas
└── main.jsx        BrowserRouter y Provider global
```

---

## 8. Errores frecuentes y cómo resolverlos

### Al publicar

| Qué pasa | Por qué | Solución |
|---|---|---|
| Anda en tu compu y falla en Vercel con "Could not resolve" | Una mayúscula distinta en un `import`. A Windows le da igual, a Vercel no (C26 1:08:34) | Escribí la ruta igual que el nombre real de la carpeta |
| 404 al recargar `/contacto/1` | Falta `vercel.json` o está mal escrito | [Etapa 0 del plan](PLAN_DE_TRABAJO.md#3-preparar-la-publicación) |
| `node_modules` aparece en GitHub y falla la publicación | Falta `.gitignore` (C27 1:15:19) | Crealo en la raíz con una línea que diga `node_modules`. Después: `git rm -r --cached node_modules`, commit y push |
| Esta guía aparece en tu repositorio | La carpeta no estaba en el `.gitignore` | [Cómo sacarla](PLAN_DE_TRABAJO.md#si-la-guía-se-coló) |
| Al profe le pide iniciar sesión | Le pasaste el link de *Deployment* o el del panel | Usá el de **Domains** |

### Al programar

| Qué pasa | Por qué | Solución |
|---|---|---|
| Pantalla en blanco | Hay un error de JavaScript | Abrí la consola con F12: dice el archivo y la línea |
| `does not provide an export named...` | El nombre no coincide o las llaves están mal (C27 1:31 y 2:30:53) | Mirá cómo se exporta: con `default`, sin llaves; sin `default`, con llaves |
| `Invalid hook call` o "called conditionally" | Un hook fuera del componente, en un `if` o después de un `return` (C27 1:28:21) | Todos los hooks, al principio del componente |
| `... of undefined` al leer el contexto | El componente quedó afuera del `Provider` | Revisá qué envuelve el Provider |
| Agregás algo y no se ve | Modificaste el estado directo | Creá una lista nueva y pasala al setter |
| No encuentra el contacto por `id` | El `id` de la dirección es texto y el tuyo es un número | `Number(contacto_id)` |
| Se borra todo al cambiar de página | Usaste `<a>` | Usá `<Link>` |
| Se recarga al enviar el formulario | Falta `event.preventDefault()` | Ponelo en la primera línea |
| Al cambiar de pantalla, quedás en la mitad de la página | React cambia el contenido, pero no mueve el scroll | Ver abajo |
| Las fotos tienen distinto tamaño | Cada una viene en su formato | `aspect-ratio: 1` y `object-fit: cover` |
| Muchos subrayados rojos en VS Code | Pueden ser avisos del revisor de código (ESLint), no errores tuyos | El profe sugiere borrar `eslint.config.js` si confunde (C27 2:31:26). Yo lo dejaría: también avisa errores reales, como un hook mal puesto. Los proyectos nuevos de Vite pueden traer otro revisor, Oxlint, con el archivo `.oxlintrc.json` |

Al ejecutar `npm run lint`, puede aparecer el aviso `only-export-components` en los archivos de contexto, porque exportan dos cosas. Afecta solo a la recarga rápida mientras programás: **no es un error**.

Para volver arriba al cambiar de página, creá este hook y llamalo al principio de `App`:

```jsx
// src/hooks/useScrollToTop.jsx
import { useEffect } from 'react'
import { useLocation } from 'react-router'

export default function useScrollToTop() {
  const { pathname } = useLocation()

  // Se ejecuta cada vez que cambia la dirección.
  useEffect(() => {
    window.scrollTo(0, 0)
  }, [pathname])
}
```

### Detalles del código de clase que conviene mejorar
El ejemplo sirve para aprender, pero no lo copies tal cual:

- En `UserDetailScreen` hay un `useContext` después de un `return`. Los hooks van arriba.
- El `id` nuevo es el largo de la lista más uno. Si borrás un elemento, se puede repetir.
- `toggleSeleccionUsuarioPorId` copia la lista, pero modifica el objeto original. Hay que copiar los dos.
- Si se vacía la lista de usuarios, desaparece también el formulario para agregar.

---

## 9. Lista de control antes de entregar

**Entrega**
- [ ] El repositorio es público y abre en incógnito
- [ ] En GitHub no están `node_modules`, esta guía, `.claude` ni las instrucciones para la IA
- [ ] El link de la página es el de **Domains** y abre en incógnito
- [ ] Lo abrió otra persona desde su celular
- [ ] Los dos links están pegados en el campus

**Consigna**
- [ ] Hay al menos un estado, un contexto y un formulario
- [ ] Hay al menos 2 páginas y una usa `useParams`
- [ ] Hay 6 componentes o más, y `App.jsx` solo tiene las rutas

**Funcionamiento**
- [ ] Recargar cualquier página no da 404
- [ ] `/contacto/999` muestra un aviso claro, y una dirección inventada también
- [ ] El formulario no acepta vacíos ni solo espacios
- [ ] No hay botones que no hagan nada
- [ ] La consola (F12) no muestra errores

**Responsive**
- [ ] Probado en 320, 375, 768, 1024, 1440 y 2000px, con el inspector o con [Responsively](https://responsively.app), la que recomendó el profe
- [ ] Sin scroll horizontal en ninguno
- [ ] Un mensaje de 150 letras seguidas no rompe el diseño

**Accesibilidad**
- [ ] El selector del inspector de Chrome muestra el tilde de contraste en los textos
- [ ] Los íconos se distinguen del fondo
- [ ] Cada campo tiene su `label` y cada imagen, su `alt`
- [ ] Los botones que son solo un ícono tienen `aria-label`

### Modelo de README para tu proyecto

```markdown
# Nombre del proyecto

Trabajo Final de Frontend, UTN.

**Página publicada:** (link de Domains)

## Desafío elegido
Qué es, para quién y qué se puede hacer.

## Librerías usadas
- React:
- react-router:
- react-icons:

## Dificultades
Qué te costó y cómo lo resolviste. Contalo con tus palabras: es lo que más le interesa al profe.

## Cómo ejecutarlo
npm install
npm run dev
```

---

## 10. Skills y agentes para Claude Code

**Es opcional:** el TP se puede hacer entero sin esto. La carpeta `.claude` de este repositorio tiene dos tipos de ayuda para Claude Code, la IA de Anthropic que trabaja dentro de tu proyecto.

- **Agente:** un ayudante con una sola tarea, que trabaja aparte y te devuelve un informe.
- **Skill:** instrucciones que la IA lee cuando el pedido coincide con ese tema.

### Cómo instalarlos
1. Agregá `.claude/` al `.gitignore` de tu proyecto. Ya está incluido en la [etapa 0 del plan](PLAN_DE_TRABAJO.md#2-poner-esta-guía-en-tu-proyecto-sin-que-se-suba).
2. Copiá la carpeta `.claude` de esta guía a la **raíz de tu proyecto**. Adentro de la guía no funciona. En Mac está oculta: se muestra con Cmd + Shift + punto.
3. Copiá `INSTRUCCIONES_PARA_IA.md` a la raíz como `CLAUDE.md`, con tus datos. Los agentes lo leen.
4. Cerrá y volvé a abrir Claude Code.

Si ya tenías una carpeta `.claude`, no la reemplaces: copiá adentro lo que te falte.

### Los agentes
Son propios de esta guía. Ninguno modifica tu código.

| Agente | Cuándo usarlo | Cómo pedirlo |
|---|---|---|
| `analista` | Antes de cada etapa: dice qué archivos hacen falta y qué repasar | "Usá el agente analista para la etapa 2" |
| `revisor` | Al cerrar cada etapa: busca errores y pasa la lista de control | "Usá el agente revisor para cerrar la etapa 2" |

Cada uno consume de tu plan de Claude: usalos una vez por etapa, no en cada cambio.

### Las skills
**No son mías:** las hicieron otros autores y se comparten con su licencia, que está en la carpeta de cada una. Están en inglés, pero podés pedirle todo en español.

| Skill | Para qué sirve | Autor y licencia |
|---|---|---|
| `frontend-design` | Que el diseño no parezca una plantilla | [Anthropic](https://github.com/anthropics/skills), Apache 2.0 |
| `ui-ux-pro-max` | Colores, contraste, letras, formularios y responsive. Necesita Python instalado | [Next Level Builder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), MIT |
| `emil-design-eng` | Detalles de botones, ventanas y transiciones | [Emil Kowalski](https://github.com/emilkowalski/skills), MIT |
| `find-animation-opportunities` | Dónde conviene una animación y dónde no | Emil Kowalski, MIT |
| `review-animations` | Revisar animaciones ya hechas. Se pide escribiendo `/review-animations` | Emil Kowalski, MIT |
| `find-skills` | Buscar otras skills | [Vercel](https://github.com/vercel-labs/skills), MIT |

Son copias del momento en que armé la guía: los autores pueden tener versiones más nuevas.

**Usalas recién en la etapa 6**, cuando todo funciona. Y ojo: a veces proponen Tailwind, otras librerías o animaciones que la consigna no pide. **Manda la consigna**, y un diseño muy llamativo no compensa un contexto que falta.

---

## ¿Encontraste un error?

Abrí un *issue* en este repositorio y lo corrijo. No subas código de tu trabajo ni datos personales.

¡Éxitos con la entrega!
