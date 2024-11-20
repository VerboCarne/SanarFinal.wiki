Documentación del Proyecto: Sanar

Contexto del Proyecto SanarAp es una aplicación móvil diseñada para brindar apoyo emocional a los usuarios a través de un chatbot empático. Este chatbot utiliza inteligencia artificial generativa para ofrecer respuestas cálidas y comprensivas, promoviendo el bienestar emocional y fomentando la expresión de los sentimientos. El proyecto se centra en un diseño intuitivo y accesible, pensando en usuarios que buscan una herramienta de acompañamiento emocional no invasiva.

Requerimientos 2.1 Descripción de los Requerimientos

Chat de Soporte Emocional: o Permite al usuario interactuar con un chatbot empático que responde de forma cálida y reflexiva. o Casos de Uso:  Iniciar una Conversación: El usuario selecciona "Nueva conversación" y el chatbot da una bienvenida inicial.  Responder a un Mensaje: El usuario envía un mensaje y recibe una respuesta contextual del chatbot.

Persistencia de Conversaciones: o Las conversaciones se guardan en la base de datos para que puedan ser revisadas posteriormente. o Casos de Uso:  Guardar Mensajes: Cada mensaje enviado y recibido es almacenado en la base de datos Room.  Cargar Conversaciones Previas: El usuario selecciona una conversación antigua para revisarla.

Interfaz Intuitiva: o Diseño minimalista para enfocarse en las interacciones emocionales. o Casos de Uso:  Interacción Visual Clara: Los mensajes del usuario y del chatbot están diferenciados visualmente.

Eficiencia del Chatbot: o El chatbot utiliza la API Generative AI para generar respuestas rápidas. o Casos de Uso:  Procesamiento del Mensaje: El chatbot recibe un mensaje, lo interpreta y genera una respuesta adecuada.

2.2 Wireframes Relacionados (Agrega imágenes de wireframes diseñados en herramientas como Figma o Adobe XD. Incluye un subtítulo para cada wireframe: Ejemplo: Pantalla de Chat). 3. Información Técnica 3.1 Versiones de Android Soportadas • Min SDK: 24 (Android 7.0 Nougat) • Target SDK: 34 (Android 14)

3.2 Permisos Utilizados • Internet: Permite la comunicación con la API de inteligencia artificial. • Access Network State: Para verificar la conectividad de la red. 3.3 Dependencias Instaladas

Room Database: o androidx.room:room-runtime:2.5.1 o androidx.room:room-ktx:2.5.1
Kotlin Coroutines: o org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3
Compose UI: o androidx.compose.ui:ui:1.5.1 o androidx.compose.material3:material3:1.2.0-alpha01
Generative AI: o com.google.generativeai:generativeai:0.2.2 3.4 Arquitectura del Proyecto El proyecto utiliza una arquitectura MVVM (Model-View-ViewModel) para una separación clara de las responsabilidades: • Model: Maneja la base de datos Room y las entidades. • ViewModel: Procesa la lógica de la aplicación, incluyendo las interacciones con la API. • View: Compuesta por pantallas de Jetpack Compose.
Código del Proyecto El código completo del proyecto se encuentra disponible en el siguiente repositorio de GitHub: https://github.com/VerboCarne/SanarAp/tree/main/app/src/main/java/com/example/sanar

Representación visual de la aplicación: https://miro.com/app/board/uXjVLC7W02I=/
