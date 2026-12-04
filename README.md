# Trivia entretenida

Juego web de trivias con Tito, un presentador cómico hecho de formas simples, por [Weveana](https://www.weveana.com).

**Jugar:** https://pattodiablo.github.io/trivia-entretenida/

## Cómo se juega

Modo **1 jugador** o **2 equipos** en un solo teléfono. El torneo recorre 5 islas flotantes hasta el trofeo:

1. **Pregunta clásica**: cuatro opciones; en equipos, pulsador y robo.
2. **Corte perfecto**: parte las frutas justo por la mitad.
3. **El más cercano**: respuestas numéricas en secreto, gana quien quede más cerca.
4. **Caras y gestos** (equipos): 60 segundos para adivinar mímicas. En solitario, **Topa topos**: 30 segundos para golpear muñecos.
5. **100 IAs dicen**: adivina las respuestas más populares del tablero.

## Edición Fiestas de Quito

Desde la portada, el botón **Edición Fiestas de Quito** (o el enlace directo https://pattodiablo.github.io/trivia-entretenida/#quito) cambia todo a modo fiestas: colores y banderines, Tito con bufanda, música con aire de pasacalle, preguntas y palabras quiteñas en las 5 islas, y el **Chullómetro**, un medidor de quiteñidad con 10 preguntas de sí o no.

## Técnico

- Un solo archivo `index.html`, sin dependencias ni compilación (solo la fuente Fredoka de Google Fonts).
- Voz de Tito con la síntesis de voz del navegador; música y efectos generados con Web Audio.
- Las preguntas de cada ronda están en arreglos dentro del script (`BANK`, `NBANK`, `GWORDS`, `FBANK`).
