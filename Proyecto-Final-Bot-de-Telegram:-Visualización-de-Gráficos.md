## Descripción del proyecto
El enfoque principal de este proyecto está en crear un bot en Telegram capaz de visualizar gráficos según input dados.

El objetivo es poder generar cuatro funcionalidades capaces que, según cada una de estas puedan ser capaz de mostrar distintos gráficos con los datos dados y/o solicitados en sí.

## Inicio y requerimientos
a-) Requerimientos previos:

- Telegram
- Para poder usar este bot es necesario tener instalado Python 3.9 o superior.
- Las librerías necesarias para su instalación son matplotlib, telebot, plotter(incluido en este repositorio).
- Un token de bot de telegram.

b-) Inicio o instalación:

- Para inicializar el bot es necesario editar el archivo "bot.py"
  debes cambiar tu token personal de bot de telegram. 
- Recuerda que tu bot debe tener su privacidad de grupo desactivada,
  con ello podrá interactuar con los mensajes del chat.
  Para lo anterior, ve 'Bot Settings' -> 'Group Privacy' en BotFather.
- Finalmente ejecuta bot.py con python 3.9 o superior.

## Comandos del bot
• Gráfico de Torta:
Se entrega un set de datos los cuales serán ordenados por frecuencia de aparición, por porcentajes en un gráfico de circular comúnmente llamado gráfico de torta.

Su sintaxis es: tortaplot(dato1 dato2 dato3 dato4 daton) cada dato separado por un espacio, sin número límite de datos.

Un ejemplo seria tortaplot(Gato Perro Tortuga Perro Perro Gato) con output:

<img src="https://i.ibb.co/Sd9cV1V/imagen-2021-12-09-195152.png" width="400" style="display: flex"/>


• Gráfico lineal: 

/lineainicio : Entrega la lista de comandos e instrucciones en textos para poder proceder con el gráfico.

X:nombre,datos : Este es el formato de input necesario para realizar la acción, ejemplo; 'x:avion,1,2,3,4', donde 1,2,3,4 son los valores de x en el par ordenado, y avion es el nombre del eje x.

Y:nombre,datos : Este es el formato de input necesario para realizar la acción, ejemplo; 'y:personas,1,2,3,4', donde 1,2,3,4 son los valores de yx en el par ordenado, y avion es el nombre del eje x.

/linearotulo : Comando que permite asignar un título a la gráfica y que funciona de manera tal que, el mensaje posterior a la llamada de este comando sea el rótulo que llevará el gráfico.

/lineaplot : Comando que concluye lo anterior, tomando el input disponible para poder realizar el gráfico y una imagen que será enviada al usuario.

<img src="https://i.ibb.co/Lryg0NG/636d829a-aab4-44f2-b116-dc60cab25230.jpg" width="400" style="display: flex"/>

• Histograma: con un set de números y el número de separaciones/bins buscados esta función crea un histograma 

Se accede con: histo=(dato1,dato2,...,dato n){bins}, el tipo de paréntesis es importante

Ejemplo en acción:

<img src="https://i.ibb.co/sjhxWX6/Captura-de-pantalla-71.png" width="400" style="display: flex"/>

• Funciones simples: 

Funcionalidad capaz de entregar un gráfico según el input que se le entregue con el formato "y = 3*x + 1". Es capaz de soportar funciones trigonométricas tales como seno y coseno, exponente y raíz cuadrada.

Ejemplo:

<img src="https://i.ibb.co/4stRVn6/function.png" width="400" style="display: flex"/>

