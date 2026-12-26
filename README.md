# CCV SimRacing

La plataforma de un campeonato de automovilismo virtual argentino que se corre en Assetto Corsa. Los pilotos se inscriben, bajan los autos y siguen las tablas de cada campeonato.

**[Abrir la página](https://campeonato-ccv.vercel.app)**

<a href="https://campeonato-ccv.vercel.app"><img src="docs/portada.webp" width="100%" alt="CCV SimRacing en la compu y en el celular"></a>

## Qué hace

- **Campeonatos.** Cada uno tiene su calendario, sus resultados y su tabla de posiciones.
- **Skins.** Una galería para ver y descargar los diseños de los autos.
- **Inscripción.** Los pilotos se anotan desde la misma página.
- **Administración.** Un panel privado para cargar pilotos, fechas y resultados.
- **Entrada animada**, con semáforo de largada y cuentavueltas.

<img src="docs/campeonatos.webp" width="100%" alt="Lista de campeonatos en curso y finalizados">

## Con qué está hecho

React, TypeScript y Vite, publicada en Vercel. Usa dos servicios para guardar la información:

- **Supabase (PostgreSQL):** campeonatos, pilotos, fechas, resultados y cuentas.
- **Cloudflare R2:** los archivos de las skins, que pasan por una API propia en Cloudflare Workers.

## Sobre este repositorio

Presenta el proyecto. El código no está publicado.

---

Hecho por **[Tomás de la Uz](https://tomasdelauz.vercel.app)**. Más proyectos en [mi perfil](https://github.com/Tomidelauz).
