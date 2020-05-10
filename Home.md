**¿Qué es control de versiones?** El control de versiones es un sistema que registra los cambios realizados sobre un archivo o conjunto de archivos a lo largo del tiempo de tal manera que sea posible recuperar versiones específicas más adelante

 _Características_
Un sistema de control de versiones debe proporcionar:
-Mecanismo de almacenamiento de los elementos que deba gestionar
-Posibilidad de realizar cambios sobre los elementos almacenados 
-Registro histórico de las acciones realizadas con cada elemento o conjunto de elementos (normalmente pudiendo volver o extraer un estado anterior del producto).
Aunque no es estrictamente necesario, suele ser muy útil la generación de informes con los cambios introducidos entre dos versiones, informes de estado, marcado con nombre identificativo de la versión de un conjunto de leyes, etc. La terminología empleada puede variar de sistema a sistema , pero a continuación se detallan algunos términos de uso común.

_Terminología_
La terminología empleada puede variar de sistema a sistema, pero a continuación se describen algunos términos de uso común

# Repositorio
***

El repositorio es el lugar en el que se almacenan los datos cambiados e históricos de cambios, a menudo en un servidor. A veces se le denomina depósito o depósito. Puede ser un sistema de archivos en un disco duro, un banco de datos, etc.

# Módulo
***

Conjunto de directorios y / o archivos dentro del repositorio que pertenecen a un proyecto común.

# Revisión ("versión")
***

Una revisión es una versión limitada de la información que se gestiona. Hay sistemas que identifican las revisiones con un contador. Hay otros sistemas que identifican las modificaciones mediante un código de detección de modificaciones. A la última versión se le suele identificar de forma especial con el nombre de HEAD. Para marcar una revisión concreta se usan los rótulos o etiquetas.

# Rotular ("etiqueta")
***

Darle a alguna versión de cada uno de los datos del módulo en desarrollo en un momento preciso un nombre común ("etiqueta" o "rótulo") para los términos de recontratación ese estado de desarrollo posterior bajo ese nombre. En la práctica se rotula a todos los archivos en un momento determinado. Para eso el módulo se "congela" durante el rotulado para imponer una versión coherente. Pero bajo ciertas circunstancias puede ser necesario utilizar versiones de algunos casos que no coinciden con las variables de los módulos del módulo.
Los tags permiten identificar de forma fácil las revisiones importantes en el proyecto. Por ejemplo, usaremos etiquetas para identificar el contenido de las versiones publicadas del proyecto.
En algunos sistemas se considera una etiqueta como una rama en la que los evolucionan, están congelados.

# Línea base ("línea de base")
***

Una revisión aprobada de un documento o archivo fuente, a partir del cual se pueden realizar cambios subsiguientes.

# Abrir rama ("rama") o ramificar
***

Un módulo puede ser ramificado o bifurcado en un instante de tiempo de forma, desde ese momento en adelante se tienen dos copias (ramas) que evolucionan de forma independiente siguiendo su propia línea de desarrollo. El módulo tiene entonces 2 (o más) "ramas". La ventaja es que se puede hacer una "fusión" de las modificaciones de ambas ramas, posibilitando la creación de "ramas de prueba" que contengan el código para evaluación, si se decide qué modificaciones realizadas en la "rama de prueba" sean preservadas, se hace una "fusión" con la rama principal. Son motivos habituales para la creación de ramas la creación de nuevas funcionalidades o la corrección de errores.

# Desplegar ("Salida", "salida", "co")
***

Un despliegue crea una copia de trabajo local desde el repositorio. Se puede especificar una revisión concreta, y por defecto se suele obtener la última.

# "Publicar" o "Enviar" ("commit", "check-in", "ci", "install", "submit")
***

Un compromiso sucede cuando una copia de los cambios hechos a una copia local es escrita o integrada sobre el repositorio.

# Conflicto
***

Un conflicto ocurre cuando el sistema no puede manejar los cambios realizados por dos o más usuarios en un mismo archivo. Por ejemplo, si se da esta secuencia de circunstancias:
1. Los usuarios X e Y despliegan versiones del archivo A en que las líneas n1 hasta n2 son comunes.
2. El usuario X envía cambios entre las líneas n1 y n2 al archivo A.
3. El usuario Y no actualiza el archivo A tras el envío del usuario X.
4. El usuario y realiza cambios entre las líneas n1 y n2.
5. El usuario e intenta posteriormente enviar esos cambios al archivo A.
El sistema es incapaz de fusionar los cambios. El usuario y debe resolver el conflicto combinando los cambios, o eligiendo uno de ellos para descartar el otro.

# Resolver
***

El acto de la intervención del usuario para atender un conflicto entre diferentes cambios al mismo archivo.
# Cambio ("cambio", "diff", "delta")
Un cambio representa una modificación específica a un archivo bajo control de versiones. La granularidad de la modificación modificó un cambio modificado entre diferentes sistemas de control de versiones.

# Lista de cambios ("lista de cambios", "conjunto de cambios", "parche")
***

En muchos sistemas de control de versiones con commits multi-cambio atómicos, una lista de cambios identifica el conjunto de cambios hechos en un único commit. Esto también puede representar una vista secuencial del código fuente, identificado que la fuente del mar examinado a partir de cualquier identificador de lista de cambios particular.

# Exportación ("exportar")
***

Una exportación es similar a un check-out, salvo porque crea un árbol de registros limpios sin los metadatos de control de versiones presentes en la copia de trabajo. Se utiliza a menudo de forma previa a la publicación de los contenidos.

# Importación ("importación")
***

Una importación es la acción de copia un árbol de directorios local (que no es en ese momento una copia de trabajo) en el repositorio por primera vez.

# Integración o fusión ("fusión")
***

Una integración o fusión de dos conjuntos de cambios sobre un archivo o un conjunto de estadísticas en una revisión unificada de dichos archivos.
-Esto puede suceder cuando un usuario, trabajando en esos relaciones, actualización su copia local con los cambios realizados, y añadidos al repositorio, por otros usuarios. Análogamente, este mismo proceso puede cambiar en el repositorio cuando un usuario intenta registrarse en sus cambios.
-Puede suceder después de que el código haya sido ramificado, y un problema anterior al ramificar mar arreglado en una rama, y ​​se puede incorporar dicho arreglo en la otra.
-Puede suceder después de que los estados hayan sido ramificados, desarrollada de forma independiente por un tiempo, y que entonces haya requerido que hayan sido fundidos de nuevo en un único tronco unificado.

# Integración inversa
***

El proceso de fundir ramas de diferentes equipos en el tronco principal del sistema de versiones.

# Actualización ("sincronización" o "actualización")
***

Una actualización integra los cambios que han sido hechos en el repositorio (por ejemplo por otras personas) en la copia de trabajo local.

# Copia de trabajo ("espacio de trabajo")
***

La copia de trabajo es la copia local de los datos de un repositorio, en un momento del tiempo o revisión específica. Todo el trabajo realizado sobre los documentos en un repositorio se realiza con éxito sobre una copia de trabajo, de ahí su nombre. Conceptualmente, es un cajón de arena o sandbox.

# Congelar
***

Significa permitir los últimos cambios (commits) para resolver las fallas a resolver en una entrega (suspender) y suspender cualquier otro cambio antes de una entrega, con el fin de obtener una versión consistente. Si no se congela el repositorio, un programa podría comenzar a resolver una falla cuya resolución no está prevista y cuya solución dé lugar a efectos colaterales imprevistos.


![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.opentix.es%2Fsistema-de-control-de-versiones%2F&psig=AOvVaw3j58N8vWo7azVUqA0YSrTS&ust=1589130215693000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCNioq8Shp-kCFQAAAAAdAAAAABAO)
