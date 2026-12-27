# Guardian de la Forja (Forge 1.20.1)

## Obtener el JAR sin instalar nada (GitHub)
1. Crea una cuenta y un repositorio nuevo en github.com.
2. Descomprime este ZIP y sube TODO el contenido (Add file > Upload files).
3. Comprueba que exista `.github/workflows/build.yml`. Es una carpeta oculta y a veces no se sube:
   en ese caso usa Add file > Create new file, escribe `.github/workflows/build.yml` y pega su contenido.
4. Pestana Actions > "Compilar mod" > Run workflow. Al terminar, descarga `guardianforja-jar`.
5. Si sale en rojo, copia el error del paso `gradle build` y enviamelo.

## En PC
Con JDK 17 y Gradle 8.8: `gradle build`. El JAR queda en `build/libs/`.

## Instalar
Forge 47.2.0 o superior para 1.20.1; copia el JAR a la carpeta `mods` (tambien en el servidor).

## Jugar
- Usa el **Suero de Ascension** para crecer (1.1x). Agachado + usar: volver a normal. No se gasta.
- Sin ascender no puedes llevar la armadura.
- Armadura completa: 1.4x (2.5 bloques), sube bloques sin saltar, vision nocturna, menos dano de caida.
- Ojo: necesitas huecos de 3 bloques de alto; equipala en un sitio despejado.

## Recetas (mesa 3x3, _ = vacio). I=bloque de hierro, G=lingote de oro, N=netherita, R=redstone
- Yelmo: GNG / IRI
- Coraza: N_N / IGI / III
- Grebas: IGI / N_N / I_I
- Botas: G_G / I_I / N_N
- Suero: _G_ / R A R / _B_  (A=manzana dorada, B=frasco vacio)
