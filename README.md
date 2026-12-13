# Ajedrez de batalla

Ajedrez en 3D donde cada pieza tiene vida, un arma (antigua o moderna) y una habilidad con enfriamiento. Gana quien derrote al rey enemigo.

Es un solo archivo (`index.html`) hecho con HTML, CSS y JavaScript. Usa three.js desde cdnjs, así que necesita internet para cargar el motor 3D.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `ajedrez-batalla`).
2. Sube `index.html` y este `README.md` a la rama `main`.
3. Ve a Settings > Pages, elige "Deploy from a branch", rama `main` y carpeta `/ (root)`.
4. En un par de minutos el juego queda en `https://TU-USUARIO.github.io/ajedrez-batalla/`.

## Modos de juego

- Dos jugadores en el mismo dispositivo.
- Contra la computadora (fácil, normal y difícil). El récord se guarda en el navegador.
- En línea (salas, partida rápida, ranking y chat): solo funciona dentro de Claude, donde la página se publicó con base de datos. En GitHub Pages ese botón avisa que no está disponible. Para tenerlo fuera de Claude hay que conectar un backend propio (por ejemplo Supabase o Firebase) y reemplazar las funciones de la sección "MENÚ Y PARTIDAS EN LÍNEA".

## Piezas

| Pieza | Arma | Habilidad |
| --- | --- | --- |
| Peón | Cuchillo | Emboscada: invisible y el siguiente ataque hace daño doble |
| Caballo | Lanza | Carga de trueno: rayo que aturde |
| Alfil | Francotirador | Dron espía: marca a un enemigo (+1 de daño) |
| Torre | Cañón | Bombardeo en área de 3x3 |
| Dama | Rifle de asalto | Hechizo de fuego: quemadura por 2 turnos |
| Rey | Espada y escudo | Resurrección (una vez por partida) |
