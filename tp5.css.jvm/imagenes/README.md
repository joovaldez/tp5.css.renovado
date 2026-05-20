 1-¿Por qué elegiste esas dos propiedades y no otras?
 - elegi esas dos propiedad porque

  2-¿Qué diferencia hay entre una pseudo-clase (:hover) y un pseudo-elemento (::before)?
  -la diferencia entre pseudo-clase y pseudo-elemento es que:
  la pseudo-clase estilizan un elemento basado en su estado o interaccion, mientas que el pseudo-elemento estilizan partes especificas o crean contenido nuevo que no existe.

  3-¿En qué orden deberían ir :hover y :active en tu CSS? Probá invertirlos y anotá qué
pasa.
- no me funciono pero esta aplicado en el visual.

  4-¿::selection es una pseudo-clase o un pseudo-elemento? ¿Cómo te das cuenta?
  -::selection es un pseudo-elemento porque actúa sobre una parte específica del contenido de un elemento: el texto que el usuario selecciona. Se identifica como pseudo-elemento porque utiliza doble dos puntos (::), que en CSS se usan para representar partes virtuales o fragmentos de un elemento, y no estados del mismo.

  6-¿Tu primer intento afectó ambas listas? ¿Cómo lo solucionaste? ¿Qué pasaría si usás
:last-child?
- si, mi primer intento afecto al primero elemnto de ambas listas(lo coloco en color verde) y al agregarle el :last-child me afacto al ultimo elemento de amba slistas(colocandolo de color rosa). para solucionarlo cree dos clases diferente (.litabla1 y .litabla2) use el litabla1 y el pseudo-cklase para que el cambio de color afecte solamente al primer elemento de la primer tabla 

7- ¿Qué diferencia hay entre object-fit: cover y object-fit: contain? Probá ambas
-la principal diferencia entre objet-fit:cover y objet-fit contein es c omo manejan la relacion de aspecto de una imagen/video  dentro de su contenedor :
cover llena todo el espacio y evitar huecos, mi4entras qye contain muestra la imagen completa  dejando espacios vacios para no recortar nada. Ambos mantienen la proporcion original dre la imagen sin distorcionarla.

 8-¿Qué valor de border-radius necesitás para que un cuadrado se vuelva círculo?
 - se necesita un border-radius de 50% para que un cuadrado se vuelta un circulo
 
9- qué aplicamos el hover sobre el article y no sobre la imagen directamente?
Aplicamos el hover sobre el article y no directamente sobre la imagen porque así el efecto se activa al pasar el mouse por cualquier parte del contenedor, no solo sobre la imagen.