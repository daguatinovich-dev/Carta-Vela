# Carta Secreta con Vela Interactiva 🕯️

Este es un pequeño detalle interactivo pensado para sorprender a alguien especial. Todo empieza en una habitación completamente a oscuras donde lo único que tienes es una pequeña llama flotando en tu cursor (o bajo tu dedo si lo abres desde el celular). 

Cuando acercas esa llama a la mecha de la vela en el centro, la habitación se ilumina con una luz cálida y aparece un pergamino. Poco a poco, como si el calor del fuego revelara tinta invisible, las palabras de la carta van apareciendo una por una hasta cerrar con un sello de lacre.

## ¿Qué hace especial a este proyecto?

* **La vela tiene vida propia:** Una vez encendida, la vela se va derritiendo de verdad durante unos 16 segundos. Verás cómo caen gotas de cera por los costados y se acumulan en el platillo dorado. Cuando se consume del todo, deja una pequeña brasa y un hilo de humo antes de volver a la oscuridad para que puedas repetirlo.
* **Ambiente íntimo:** Mientras está encendida, flotan partículas de luz cálida y pequeños corazones en el fondo.
* **Funciona en cualquier pantalla:** Puedes abrirlo tanto en una computadora como en un teléfono; se adapta solo y responde al tacto sin problemas.

## Cómo ponerle tu propio mensaje

No necesitas saber programar para cambiar lo que dice la carta. Si abres el archivo `carta_secreta_con_vela_interactiva.html` con el bloc de notas o cualquier editor de texto, busca la sección `LETTER_CONFIG` casi al principio del código y cambia los textos entre comillas:

```javascript
const LETTER_CONFIG = {
  greeting: "Mi amor,",
  paragraphs: [
    "Escribe aquí el primer párrafo de tu carta...",
    "Y aquí el segundo párrafo..."
  ],
  signature: "Siempre tuyo",
  burnDurationSeconds: 16.0
};
```

## Cómo usarlo

No hace falta instalar absolutamente nada. Haz doble clic en el archivo `carta_secreta_con_vela_interactiva.html` para abrirlo en tu navegador, o súbelo a GitHub Pages para compartirlo con un enlace.