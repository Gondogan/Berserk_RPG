<div align="center">

  <img src="assets/brand-of-sacrifice.png" alt="Berserk RPG Logo" width="120" />

  <h1>BERSERK RPG — Crónicas del Eclipse</h1>

  <p>
    <strong>Supervivencia implacable, acero contra la oscuridad y programación orientada a objetos pura en Java.</strong>
  </p>

  <!-- Badges del Proyecto -->
  <p>
    <img src="https://img.shields.io/badge/Proyecto-Combate_RPG-991B1B?style=for-the-badge" alt="Proyecto Combate RPG" />
    <img src="https://img.shields.io/badge/Lenguaje-Java_POO-0B0B0D?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java POO" />
    <img src="https://img.shields.io/badge/Curso-1º_DAW_Nebrija-7F1D1D?style=for-the-badge" alt="1º DAW Nebrija" />
  </p>

  <p>
    <a href="#-sobre-el-proyecto">Sobre el Proyecto</a> •
    <a href="#-stack-tecnológico">Stack Tecnológico</a> •
    <a href="#-arquitectura-del-sistema">Arquitectura</a> •
    <a href="#-personajes-y-sendas">Personajes y Sendas</a> •
    <a href="#-mecánicas-de-combate">Combate</a> •
    <a href="#-instalación-y-ejecución">Ejecución</a> •
    <a href="#-equipo-de-desarrollo">Equipo</a>
  </p>

</div>

---

## Sobre el Proyecto

**Berserk RPG** es un videojuego de rol y combate táctico por turnos ejecutado en consola, desarrollado en **Java** como proyecto intermodular del segundo trimestre de **1º de Desarrollo de Aplicaciones Web (DAW)** en el Centro Nebrija de Formación Profesional.

Inspirado en el universo de fantasía oscura creado por Kentaro Miura, el juego pone al jugador en la piel de los miembros clave de la Banda del Halcón para sobrevivir a tres sendas hostiles antes de enfrentarse al juicio final en el **Dominio de la Calavera**. El desarrollo sigue estrictamente los principios de **Programación Orientada a Objetos (POO)**: encapsulación, herencia, polimorfismo y separación limpia de responsabilidades por paquetes.

---

## Stack Tecnológico

### Lenguaje & Entorno de Desarrollo
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Eclipse](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)
![POO](https://img.shields.io/badge/Arquitectura-POO_Modular-991B1B?style=for-the-badge)

### Control de Versiones & Flujo Colaborativo
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitKraken](https://img.shields.io/badge/GitKraken-179287?style=for-the-badge&logo=gitkraken&logoColor=white)

---

## Arquitectura del Sistema

El código fuente está organizado en **7 paquetes funcionales**, evitando clases monolíticas y separando el motor de combate, el estado global de la partida, el mapa y las entidades:

```text
Berserk_RPG/
├── 📁 assets/
│   └── brand-of-sacrifice.png        # Emblema minimalista de la Marca del Sacrificio
├── 📁 src/
│   ├── 📁 controller/
│   │   └── Main.java                 # Punto de entrada limpio de la aplicación
│   ├── 📁 game/
│   │   ├── Juego.java                # Bucle principal y navegación entre menús
│   │   ├── EstadoJuego.java          # Control de progreso, sendas completadas y desbloqueos
│   │   ├── FaseJuego.java            # Gestión de estados de la aventura
│   │   └── Narrador.java             # Ambientación narrativa, diálogos y formato en consola
│   ├── 📁 characters/
│   │   ├── Personajes.java           # Clase abstracta base (atributos, inventario, pasivas)
│   │   ├── Guts.java                 # Subclase tanque/daño bruto (Pasiva: Marca del Sacrificio)
│   │   ├── Griffith.java             # Subclase velocidad/crítico (Pasiva: Presencia Divina)
│   │   ├── Casca.java                # Subclase equilibrada y defensiva
│   │   └── EstadoPersonaje.java      # Enum de estados alterados en combate
│   ├── 📁 enemies/
│   │   ├── Enemigo.java              # Clase base para las criaturas del mundo
│   │   ├── EnemigoBasico.java        # Enemigos estándar de cada senda
│   │   ├── JefeFinal.java            # Jefes de senda y Skull Knight (Fase 1)
│   │   └── JefeFinalFase2.java       # Transformación final de Skull Knight con Horda Muerta
│   ├── 📁 combat/
│   │   ├── Combate.java              # Motor de turnos por velocidad, cálculo de daño y huida
│   │   └── ResultadoCombate.java     # Enum de resolución (VICTORIA, DERROTA, HUIDA)
│   ├── 📁 skills/
│   │   ├── Habilidades.java          # Clase base de movimientos
│   │   ├── Ataque.java               # Ataques básicos con escalado de daño
│   │   └── HabilidadEspecial.java    # Técnicas avanzadas con coste de energía
│   ├── 📁 map/
│   │   ├── Zona.java                 # Abstracción de escenarios explorables
│   │   ├── Senda1.java               # El Asedio de Midland
│   │   ├── Senda2.java               # El Bosque de los Árboles Espíritu
│   │   ├── Senda3.java               # El Altar de la Invocación
│   │   └── ZonaFinal.java            # El Dominio de la Calavera
│   └── 📁 store/
│       ├── Tienda.java               # Mercado de pociones y mejoras permanentes
│       └── GestorRecompensa.java     # Cálculo de oro y experiencia tras cada victoria
└── README.md                         # Documentación oficial del proyecto