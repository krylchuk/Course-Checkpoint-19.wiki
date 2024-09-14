# 1 ¿Qué es Heroku? 

![heroku](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ec/Heroku_logo.svg/640px-Heroku_logo.svg.png)

Es una plataforma en la nube que permite a los desarrolladores web crear, ejecutar y gestionar aplicaciones o paginas web. Es fácil de usar y ofrece herramientas y servicios que ayudan a desplegar aplicaciones sin necesidad de preocuparse por la infraestructura técnica. Con Heroku, nosostros podemos subir el código, gestionar nustros bases de datos y escalar la aplicación según necesites, todo eso de manera muy sencilla. Ideal usarlo  para proyectos pequeños y grandes, ya que permite a los programadores concentrar en escribir código en lugar de administrar servidores. Heroku da posibilidad de crear  conexion entre nuestro repositorio Github y nuestro servidor de Heroku, lo que facilita el proceso de las actualizaciones de nuestro proyecto, porque podemos desplegar cambios y fusionarlos de manera casi instantánea.

Heroku ofrece una gran variedad de lenguajes sobre los que construir las aplicaciones que se ejecutarán en la plataforma. Actualmente soporta los siguientes lenguajes, con documentación personalizada para cada uno de ellos en la página oficial de Heroku:

* NodeJS
* Ruby
* Java
* PHP
* Python
* Go
* Scala
* Cloiure

### Ventajas de utilizar Heroku
Como principal ventaja para decidirse a utilizar Heroku, podemos encontrar la rapidez con la que se puede publicar una aplicación y en consecuencia que al momento de publicarla está se encuentre activa y preparada para recibir peticiones sin tener que realizar configuraciones adicionales. También cabe destacar la amplia variedad de lenguajes que soporta por lo que la elección de sobre que tecnología se quiere realizar una aplicación web, un proceso de gestión de colas, etc. Dependerá principalmente del desarrollador. Adicionalmente las facilidades de escalado de la aplicación conforme está lo demande y la estabilidad que ofrece la plataforma al estar apoyada sobre AWS (Amazon Web Service) garantiza un rendimiento y disponibilidad excelentes.

### Desventajas de utilizar Heroku
La principal desventaja con la que cuenta Heroku se centra en la construcción de grandes aplicaciones sobre las cuales el número de peticiones y procesos que se ejecutan de forma diaria hace que se necesite de una infraestructura totalmente optimizada y personalizada, las cuales suponen un gran desafío si el desarrollo de esas grandes aplicaciones se realiza con Heroku. Adicionalmente añadir que dependiendo de la funcionalidad que se quiera dar a la aplicación los add-ons ofrecidos por la plataforma pueden ser algo escasos y a su vez bastante costosos si necesitamos de planes superiores para garantizar que cumplimos con los requerimientos esperados.


Otras alternativas de Heroku:


| **Plataforma**          | **Ventajas**                                                                                       | **Desventajas**                                                                                  |
|-------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| **Fly.io**               | - Permite a los clientes iniciar aplicaciones cerca de los usuarios finales.                                                | - Menos maduro en comparación con plataformas más establecidas.                                |
|                         | -Permite escalabilidad automática tambien soporte para contenedores.                                      | - Documentación y comunidad más pequeñas.                                                        |
|                         | - Buen soporte si tenemos bases de datos distribuidas.                                                   |                                                                                                 |
| **Cloudflare Workers**   | - Perfecto para ejecutar el сódigo en el edge (сerca de los usuarios).                               | - Util para aplicaciones сomplejas con dependencias de estado (bases de datos tradicionales). |
|                         | -  Promete tener entre sus características el despliegue rápido, funcionar en veloсidad de milisegundos alrededor de mundo y estar disponible en 0ms de manera global, en la que la región en donde se encuentre tu sitio no sea un problema.                                                                  | - Modelo de programación único basado en trabajadores, lo que  requere un aprendizaje.     |
| **Vercel**               | - Ideal para despliegue de aplicaciones front-end y proyectos Next.js.                           | - No es util para aplicaciones backend complejas o сuand  bases de datos son grandes.             |
|                         | - Implementación continua y automatizada con cada push al repositorio.                             | - Planes de pago son bastante costosos a medida que la aplicación crece.                        |
|                         | - Soporte para funciones serverless.                                           |                                                                                                 |
| **Netlify**              | - Fácil de usar, comodo para sitios web estáticos y frontends.                                      | - No se puede utilizar para aplicaciones más complejas o con muchas necesidades de backend.                  |
|                         | - Automatización del despliegue y tambien herramientas de integración continua.                            | - No es lo mejor usar para proyectos grandes que requieren grande infraestructura backend.       |
|                         | - Permite desplegar tus sitios de manera gratuita en una red global, y destaca para tener proyectos construidos bajo arquitectura jamstack, usando React, Next JS, Vue Js, Svelte , Gatsby entre otros.                                                     
| **Railway**              | - Muy fácil de usar para proyectos pequeños y medianos.                                            | - Límites de uso gratuitos bajos comparando con otras plataformas.                           |
|                         | - Permite comenzar a construir en una aplicación en lenguajes como JavaScript, TypeScript, Python, PHP, Go, Ruby, Rust, así como de sus respectivos frameworks y librerías, con bases de datos como MySQL, Postgres, Mongo y Redis así como de diferentes empaquetadores ..                            | - Puede no ser la mejor opción para aplicaciones muy complejas o de alto tráfico.                |
|                         | - Interfaz limpia y nativa para desarrolladores.                                                    |                                                                                                 |
| **Render**               | - Ofrece despliegue completo tanto para frontend como para backend, incluyendo bases de datos.     | - Puede ser más complejo que otras opciones para principiantes.          |
|                         | - Fácil de usar con automatización del despliegue a partir de repositorios de Git.                 | - Tiene plan gratuito limitado comparando con otras plataformas.                                  |
|                         | - Aplicaciones con Django/flask, Rails Y Express, GraphQL Y Rest. Sitios estáticos con React, Gatsby y Hugo. Bases de datos con Postgres y Redis. Es capaz de leer contenedores de Docker.                        |                                                                                                |


# ¿Qué es Redux?

![redux](https://res.cloudinary.com/practicaldev/image/fetch/s--I5TnGsND--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://photos.collectednotes.com/photos/642/659aa7d2-f213-4027-a725-d782af88535e)

Redux es una librería para controlar el estado de nuestras aplicaciones web fácilmente, de una forma consistente entre cliente y servidor, testeable y con una gran experiencia de desarrollo. Permite gestión del estado global de nuestra aplicación. Redux es muy util para proyectos grandes y complejos, donde varios componentes necesitan tener y gestionar el mismo estado. Su funcionalidad nos permite almacenar el estado de nuestra applicación en un solo árbol de estado(store), lo que nos facilita su seguimiento y depuración.

Para instalar Redux es igual que cualquier librería que esté en `npm:`

 `npm i -S redux`

Luego podemos importarlo como cualquier otro módulo:

 `import redux from "redux";`


Internamente va a descargar dos dependencias:

* [loose-envify](https://github.com/zertosh/loose-envify) - Inyecta variables de entorno
* [lodash](https://github.com/lodash/lodash) - Colección de funciones utilitarias para programación funcional

## Componentes básicos de Redux :

![redux](https://keepcoding.io/wp-content/uploads/2023/08/image-156.png)

### Acción

Una acción es un objeto con al menos una propiedad que indica el tipo de la acción y, si es necesario, un payload que contiene cualquier dato que sea necesario para efectuar nuestra acción.
```
	"type": "ADD_TODO",
	"payload": {
		"text": "Aprender Redux"
	}
```

### Reducer

Un reducer es una función pura que recibe el estado actual de nuestra app y una acción, y retorna un nuevo estado. Si una acción describe que algo ocurrió, un reducer se encarga de indicar cómo nuestra app reacciona a ese cambio.
```
const initialState = []
 
function todoReducer(state = initialState, action) {
  switch (action.type) {
    case 'ADD_TODO':
      return { ...state, action.payload }
    case 'REMOVE_TODO':
        return state.filter(todo => todo.id !== action.payload.id);
    case 'TOGGLE_TODO':
        return state.map(todo => {
            if (todo === action.payload) {
                todo.done = !todo.done
                return todo;
            }
            return todo;
        });
	case 'SET_TODOS':
        return action.payload;
    default:
      return state
  }
}
```

### Store

 Este es quien se enсarga de reunir a los anteriores mencionados y tiene como responsabilidades:

* Contener el estado de la aplicación.
* Proveer este estado сuando sea requerido
* Permitir que un estado sea modifiсado vía un dispatch
* Registra y anula los listeners que escuchan el cambio de nuestro estado

```
export const store = configureStore({
    reducer: {
        counter: counterSlice.reducer,
        pokemon: pokemonSlice.reducer,
        [todosApi.reducerPath]: todosApi.reducer,
        
    },
    middleware: (getDefaultMiddleware) => getDefaultMiddleware().concat(todosApi.middleware),
    
});
```
## ¿Por qué usamos Redux ?

Para simplificar el manejo de estado en aplicaciones сomplejas: en el caso cuando el estado de la aplicación se vuelve difícil de controlar y propagar a través de muchos componentes.
Cuando hay neсesidad de un flujo claro de datos: Redux obliga que los cambios de estado pasan de manera predecible y con las reglas bien definidos, lo que facilita la depuración y la comprensión de cómo funciona el programa.
Ejemplo: Si tienes una apliсación que maneja muсhas interaсciones, como un editor de texto сolaborativo, donde varias personas están editando un doсumento al mismo tiempo y necesitas sinсronizar esos cambios.


## Cuándo usamos Redux ?

Debido a que el store de Redux nos ofrece un modelo de datos más consistente y seguro a la vez que nos permite gestión sencilla de múltiples fuentes de datos y centraliza nuestro estado, dtenemos qye pensar en utilizar Redux en proyectos medianos a grandes, donde la cantidad de componentes sea mayor y, a su vez, estos necesiten acceder a la misma parte del estado. Hay que tener en cuenta que el objetivo de Redux no es hacer que nuestra aplicación tenga un funcionamiento más rápido, sino que sea más fácil de mantener, pensando en él como un gran organizador que nos ayude a estructurar y mantener nuestra app de una forma más simple. Redux podría ser útil si estamos creando una tienda de comercio electrónico donde queremos mantener el carrito del usuario guardado a través de rutas, cambios de página, etc. Como el estado del carrito tendría que estar en un nivel superior de la aplicación, no querríamos pasar props a través de cada capa de nuestros componentes. Tambien Usamos Redux:
* Cuando necesitanos cambiar el estado de nuestra aplicación de forma frecuente.
* сuando varios desarrolladores trabajen en el mismo proyecto.
* Cuando la actualización del estado tiene la lógica bastante compleja y la aplicacion en general es grande y compleja.
* Cuando necesitamos un estado en muchos componentes de nuestra aplicación y queremos saber cómo se actualiza ese estado a lo largo del tiempo.

## Cuándo no es recomendable usar Redux?

Cuando trabajamos con aplicaciones simples, Redux puede agregar una complejidad innecesaria, como consecuancia el código sea más difícil de manejar.

Los desarrolladores deben comprender bien conceptos y actualizarse constantemente.

Verbosidad - Esto puede provocar que la base de código sea más extensa y difícil de leer.

Redux puede causar problemas de rendimiento, especialmente en grandes aplicaciones donde se desencadenan muchas acciones y cambios de estado.





# ¿Qué es un HOC?
Un **HOC**, o _Higher Order Component_, es una función que recibe un
componente y devuelve otro componente, pero con funcionalidades
adicionales o modificadas. Los HOC son como una forma de envolver un
componente existente con nueva lógica, sin alterar el componente
original.

## Beneficios de los componentes de alto orden en React
1. El principal beneficio de los HOCs es **la reutilización de lógica**.
Si, por ejemplo, tenemos varias funcionalidades comunes que se
deben compartir entre diferentes componentes, en vez de duplicar
esta lógica en cada componente, podemos aislarla en un HOC y
simplemente envolver los componentes con él. Esto permite tener
un código más limpio y mantenible.
2. Con los HOC, podemos **separar las preocupaciones** de la
aplicación de manera efectiva. Podemos tener un HOC para la
autenticación, otro para el enrutamiento y otro para la gestión de
estados, manteniendo cada aspecto de la aplicación en su propio
lugar.
3. Al encapsular la lógica en componentes de alto orden, podemos
**probar cada parte de la aplicación de manera más eficiente**, ya
que podemos aislar y probar cada HOC por separado.
4. Los HOC dan la **flexibilidad** de agregar o quitar funcionalidades
en función de las necesidades de la aplicación. Podemos usar
múltiples HOC en un componente si es necesario.

## Ejemplo práctico de un HOC
Si tenemos un componente de React que realiza una función
específica, como la autenticación de usuarios y queremos
usar esta funcionalidad en varios lugares de la aplicación. En
vez de implementar la lógica de autenticación en cada componente que necesita
autenticación, podemos crear un HOC para manejarlo, que envuelva a los
componentes existentes y les proporcione la funcionalidad de
autenticación.

```jsx
// Definimos un HOC para la autenticación
function requiereAutenticacion (ComponenteEnvuelto) {
  return function RequiereAutenticacion (props) {
  // Aquí podemos implementar la lógica de autenticación
  // Por ejemplo, verificamos si el usuario está autenticado y renderizamos el componente envuelto solo si está autenticado.
    if (usuarioAutenticado) {
      return <ComponenteEnvuelto {...props} />;
    } else {
      return <p>Inicia sesión para acceder a esta función.</p>;
    }
  };
}
// Uso del HOC
const ComponenteProtegido = requiereAutenticacion(MiComponente);
```

En este ejemplo, ``` requiereAutenticacion ``` es un HOC que
toma ```MiComponente``` y devuelve un nuevo componente
que incluye lógica de autenticación. De esta manera,
podemos mantener la lógica de autenticación en un solo
lugar y reutilizarla en toda la aplicación.
## ¿Cuándo y porque utilizamos HOCs?
1. Cuando necesitamos compartir la lógica entre diferentes components, para no
duplicar el codigo podemos crear un HOC y encapsularlo.
2. Cuando necesitamos modificar o agregar props al componente, que ya existe, con un
HOC podemos proporcionar estas props adicionales.
3. Podemos usar HOCs para implementar lógica condicional de renderizado, para mostrar
un componente si de cumplen condiciones determinadas (como en el ejemplo de
autenticación de usuario).
4. Cuando para algunos componentes hay que manejar el mismo estado o efectos
secundarios, con un HOC se puede centralizar etsa lógica.

### Algunos ejemplos de uso
1. Para manejar errores podemos crear un HOC que envuelva un componente y maneje
errores en su renderizado.

```jsx
   const conLimiteDeError = (ComponenteEnvuelto) => {
       return class extends React.Component {
           constructor(props) {
               super(props);
               this.state = { tieneError: false };
           }

           static obtenerEstadoDerivadoDeError(error) {
               return { tieneError: true };
           }

           render() {
               if (this.state.tieneError) {
                   return <h1> Algo salió mal.</h1>;
               }

               return <ComponenteEnvuelto {...this.props} />;
           }
       };
   };
   ```

2. Para conectarse a una API un HOC puede tener la lógica de conexión a una API y
proporcionar los datos al componente que envuelve.

 ```jsx
   const conObtencionDeDatos = (ComponenteEnvuelto, fuenteDeDatos) => {
       return class extends React.Component {
           state = { data: null, loading: true };

           componentDidMount() {
               fetch(fuenteDeDatos)
                   .then(response => response.json())
                   .then(data => this.setState({ data, loading: false }));
           }

           render() {
               const { data, loading } = this.state;
               return loading ? <p>Loading...</p> : <ComponenteEnvuelto data={data} {...this.props} />;
           }
       };
   };
   ```
3. Para inyectar estilos o clases CSS al componente, que permite separar el componente de la
lógica de estilo.
Si tenemos un componente simple que muestra un mensaje:

```jsx
const Mensaje = ({ texto }) => {
    return <div>{texto}</div>;
};
```

Podemos crear un HOC que agrega un borde al componente:

```jsx
const conBorde = (ComponenteEnvuelto) => {
    return (props) => {
        return (
            <div style={{ border: '1px solid red', padding: '10px' }}>
                <ComponenteEnvuelto {...props} />
            </div>
        );
    };
};

const MensajeConBorde = conBorde(Mensaje);

// Usamos el componente MensajeConBorde
const App = () => {
    return < MensajeConBorde texto="Mi mensaje!" />;
};
```
## Riesgos a considerar al usar HOCs

- **No Modificar el Componente Original**: Un HOC no debe
modificar directamente comportamiento original del componente
que envuelve ni su estado. En cambio, debe devolver un nuevo
componente con la lógica adicional.
- **Pasar todas las props**: Asegúrarse de pasar todas las props al
componente envuelto para no perder ninguna funcionalidad.
- **Tener nomenclatura clara**: Dar nombres descriptivos a los
HOCs para que otros desarrolladores puedan entender fácilmente
su propósito.
