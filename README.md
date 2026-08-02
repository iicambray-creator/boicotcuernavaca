# boicotcuernavaca
Desde el cielo hasta el mar, palestina vencerá

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Seis Apartados</title>

<style>

  /* =========================
     CONFIGURACIÓN GENERAL
     ========================= */

  :root {
    --bg-deep: #0a0c1f;
    --bg-mid: #12153a;
    --gold: #e3c17e;
    --gold-dim: #b89a5e;
    --text: #f2efe7;
    --muted: #a7a4c4;
  }

  * {
    box-sizing: border-box;
  }

  html {
    scroll-behavior: smooth;
  }

  body {
    margin: 0;
    min-height: 100vh;

    background:
      radial-gradient(
        ellipse at 20% 0%,
        #191d4a 0%,
        var(--bg-deep) 55%
      ),
      radial-gradient(
        ellipse at 80% 40%,
        var(--bg-mid) 0%,
        transparent 60%
      ),
      var(--bg-deep);

    color: var(--text);
    font-family: Arial, sans-serif;

    display: flex;
    justify-content: center;
    align-items: center;

    padding: 50px 20px;
  }


  /* =========================
     CONTENEDOR
     ========================= */

  .container {
    width: 100%;
    max-width: 800px;
  }


  /* =========================
     TÍTULO
     ========================= */

  h1 {
    text-align: center;

    font-size: clamp(2rem, 6vw, 4rem);

    margin: 0 0 50px;

    color: var(--gold);

    letter-spacing: 0.05em;
  }


  /* =========================
     APARTADOS
     ========================= */

  .section {
    width: 100%;

    margin-bottom: 18px;

    border: 1px solid rgba(227, 193, 126, 0.25);

    border-radius: 14px;

    background:
      linear-gradient(
        160deg,
        rgba(255,255,255,0.05),
        rgba(255,255,255,0.01)
      );

    backdrop-filter: blur(6px);

    overflow: hidden;

    transition:
      border-color 0.3s ease,
      box-shadow 0.3s ease;
  }


  /* =========================
     BOTÓN
     ========================= */

  .section-button {
    width: 100%;

    padding: 25px;

    border: none;

    background: transparent;

    color: var(--gold);

    font-size: 1.5rem;

    cursor: pointer;

    text-align: center;

    transition:
      background 0.3s ease,
      color 0.3s ease;
  }

  .section-button:hover {
    background: rgba(227, 193, 126, 0.08);
  }


  /* =========================
     CONTENIDO OCULTO
     ========================= */

  .content {
    max-height: 0;

    overflow: hidden;

    transition:
      max-height 0.5s ease,
      padding 0.5s ease;

    padding: 0 25px;
  }


  /* =========================
     CONTENIDO ABIERTO
     ========================= */

  .section.open {
    border-color: rgba(227, 193, 126, 0.55);

    box-shadow:
      0 0 25px rgba(227, 193, 126, 0.08);
  }

  .section.open .content {
    padding: 10px 25px 30px;
  }


  /* =========================
     LETRAS
     ========================= */

  .letters {
    display: grid;

    grid-template-columns:
      repeat(3, 1fr);

    gap: 15px;
  }

  .letter {
    padding: 25px;

    text-align: center;

    border-radius: 10px;

    border: 1px solid rgba(255,255,255,0.08);

    background:
      rgba(255,255,255,0.03);

    color: var(--text);

    font-size: 1.2rem;

    transition:
      transform 0.3s ease,
      background 0.3s ease;
  }

  .letter:hover {
    transform: translateY(-4px);

    background:
      rgba(227, 193, 126, 0.08);
  }


  /* =========================
     MÓVIL
     ========================= */

  @media (max-width: 600px) {

    .letters {
      grid-template-columns:
        repeat(2, 1fr);
    }

    .section-button {
      padding: 22px;
    }

  }

</style>
</head>


<body>

<div class="container">

  <h1>Seis Apartados</h1>


  <!-- =========================
       APARTADO 1
       ========================= -->

  <div class="section">

    <button class="section-button">
      1
    </button>

    <div class="content">

      <div class="letters">

        <div class="letter">A</div>
        <div class="letter">B</div>
        <div class="letter">C</div>
        <div class="letter">D</div>
        <div class="letter">E</div>
        <div class="letter">F</div>

      </div>

    </div>

  </div>


  <!-- =========================
       APARTADO 2
       ========================= -->

  <div class="section">

    <button class="section-button">
      2
    </button>

    <div class="content">

      <div class="letters">

        <div class="letter">A</div>
        <div class="letter">B</div>
        <div class="letter">C</div>
        <div class="letter">D</div>
        <div class="letter">E</div>
        <div class="letter">F</div>

      </div>

    </div>

  </div>


  <!-- =========================
       APARTADO 3
       ========================= -->

  <div class="section">

    <button class="section-button">
      3
    </button>

    <div class="content">

      <div class="letters">

        <div class="letter">A</div>
        <div class="letter">B</div>
        <div class="letter">C</div>
        <div class="letter">D</div>
        <div class="letter">E</div>
        <div class="letter">F</div>

      </div>

    </div>

  </div>


  <!-- =========================
       APARTADO 4
       ========================= -->

  <div class="section">

    <button class="section-button">
      4
    </button>

    <div class="content">

      <div class="letters">

        <div class="letter">A</div>
        <div class="letter">B</div>
        <div class="letter">C</div>
        <div class="letter">D</div>
        <div class="letter">E</div>
        <div class="letter">F</div>

      </div>

    </div>

  </div>


  <!-- =========================
       APARTADO 5
       ========================= -->

  <div class="section">

    <button class="section-button">
      5
    </button>

    <div class="content">

      <div class="letters">

        <div class="letter">A</div>
        <div class="letter">B</div>
        <div class="letter">C</div>
        <div class="letter">D</div>
        <div class="letter">E</div>
        <div class="letter">F</div>

      </div>

    </div>

  </div>


  <!-- =========================
       APARTADO 6
       ========================= -->

  <div class="section">

    <button class="section-button">
      6
    </button>

    <div class="content">

      <div class="letters">

        <div class="letter">A</div>
        <div class="letter">B</div>
        <div class="letter">C</div>
        <div class="letter">D</div>
        <div class="letter">E</div>
        <div class="letter">F</div>

      </div>

    </div>

  </div>

</div>


<script>

  /*
   * =========================
   * APERTURA DE APARTADOS
   * =========================
   */

  const sections =
    document.querySelectorAll(".section");


  sections.forEach(section => {

    const button =
      section.querySelector(".section-button");

    const content =
      section.querySelector(".content");


    button.addEventListener("click", () => {

      const isOpen =
        section.classList.contains("open");


      /*
       * Si ya estaba abierto,
       * lo cerramos.
       */

      if (isOpen) {

        section.classList.remove("open");

        content.style.maxHeight = "0px";

        return;
      }


      /*
       * Abrimos el apartado.
       */

      section.classList.add("open");

      content.style.maxHeight =
        content.scrollHeight + "px";

    });

  });


  /*
   * =========================
   * AJUSTAR ALTURA AL CAMBIAR
   * EL TAMAÑO DE LA VENTANA
   * =========================
   */

  window.addEventListener("resize", () => {

    document
      .querySelectorAll(".section.open .content")
      .forEach(content => {

        content.style.maxHeight =
          content.scrollHeight + "px";

      });

  });

</script>

</body>
</html>
