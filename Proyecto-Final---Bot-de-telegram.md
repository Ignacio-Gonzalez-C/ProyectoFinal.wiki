# Bot Visualización de Gráficos
## Descripción del proyecto
El enfoque principal de este proyecto está en crear un bot en Telegram capaz de visualizar gráficos según input dados.

El objetivo es poder crear cuatro funcionalidades capaces que, según cada una de éstas puedan ser capaz de mostrar distintos gráficos con los datos dados y/o solicitados en sí.

## Comandos del bot
• Gráfico de Torta:

• Gráfico lineal: 

/lineainicio : Entrega la lista de comandos e instrucciones en textos para poder proceder con el gráfico.

X:nombre,datos : Este es el formato de input necesario para realizar la acción, ejemplo; 'x:avion,1,2,3,4', donde 1,2,3,4 son los valores de x en el par ordenado, y avion es el nombre del eje x.

Y:nombre,datos : Este es el formato de input necesario para realizar la acción, ejemplo; 'y:personas,1,2,3,4', donde 1,2,3,4 son los valores de yx en el par ordenado, y avion es el nombre del eje x.

/linearotulo : Comando que permite asignar un título a la gráfica y que funciona de manera tal que, el mensaje posterior a la llamada de este comando sea el rotulo que llevará el gráfico.

/lineaplot : Comando que concluye lo anterior, tomando los input disponibles para poder realizar el gráfico y una imagen que será enviada al usuario.

• Histograma: 

• Funciones simples: 

## Inicio y requerimientos
a-) Requerimientos previos:

- Telegram
- Para poder usar este bot es necesario tener instalado Python 3.9 o superior.
- Las librerías necesarias para su instalación son matplotlib, telebot, plotter...
- ...

b-) Inicio:

- Para inicializar el bot es necesario correr el archivo "bot.py(ejemplo, despues se actualiza)", se puede utilizar:
> py bot.py




