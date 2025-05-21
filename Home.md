Welcome to the snack-in wiki!
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Snack In - Tostilocos</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f8f8f8;
      color: #333;
    }

    header, footer {
      background-color: #28a745;
      color: white;
      padding: 30px;
      text-align: center;
    }
header h1 {
    font-size: 4em;
  }

  header p {
    font-size: 2em;
  }
    .container {
      width: 80%;
      margin: 0 auto;
      padding: 20px;
    }
	header nav{
	font-size: 20px; 
	}
	.header-logo {
  position: absolute;
  top: 10px;
  width: 400px;
  height: auto;
}

.header-logo img {
  width: 100%;
  height: auto;
}

.header-logo.izquierda {
  left: 10px;
}

.header-logo.derecha {
  right: 10px;
}

.header-texto {
  max-width: 700px;
  margin: 0 auto;
}

    h1, h2 {
      font-size: 2em;
    }

    .productos {
      display: flex;
      justify-content: space-around;
      flex-wrap: wrap;
    }

    .producto {
      background-color: white;
      padding: 20px;
      margin: 10px;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
      text-align: center;
      width: 200px;
	  font-size: 5
	 0px; 
    }

    .producto img {
      width: 100%;
      border-radius: 10px;
    }

    .precio {
      font-size: 1.5em;
      color: #28a745;
      font-weight: bold;
    }

    footer {
      background-color: #333;
      padding: 10px;
    }

    .contacto {
      margin-top: 20px;
      background-color: #28a745;
      padding: 15px;
      color: white;
      border-radius: 5px;
      text-align: center;
    }
  </style>
</head>
<body>

  <!-- ====== ENCABEZADO GENERAL ====== -->
  <header>
   <div style="text-align: center; flex: 1;">
    <h1>Snack In</h1>
    <p>¡Los mejores tostilocos para dejarte con la boca abierta!</p>
	 </div>
	 <div class="header-logo izquierda">
	<img src="s.png" alt="logo izquierdo">
	</div>
	<div class="header-logo derecha">
	 <img src="s.png" alt="Logo Derecho">
	 </div>
	 <nav style="margin-top;">
  <a href="#menu" style="color: white; margin: 0 15px; text-decoration: none; font-weight: bold;">Menú</a>
  <a href="#sobre-nosotros" style="color: white; margin: 0 15px; text-decoration: none; font-weight: bold;">Sobre Nosotros</a>
  <a href="#vision-mision" style="color: white; margin: 0 15px; text-decoration: none; font-weight: bold;">Visión y Misión</a>
  <a href="#soporte" style="color: white; margin: 0 15px; text-decoration: none; font-weight: bold;">Soporte</a>
</nav>
  </header>

  <div class="container">

    <!-- ====== APARTADO: MENÚ ====== -->
    <section id="menu">
      <h2>Menú de Tostilocos</h2>

      <div class="productos">
        <div class="producto">
          <img src="https://serviciosapp.casaley.com.mx/rails//Images/07501011127012/07501011127012.2.jpg" alt="Tostilocos Salsa Verde">
          <h3>Tostilocos Salsa Verde</h3>
          <p>Disfruta de un sabor único combinado con tostitos salsa verde muy delicioso.</p>
          <p class="precio">$55</p>
        </div>

        <div class="producto">
          <img src="https://res.cloudinary.com/riqra/image/upload/w_656,h_656,c_limit,q_auto,f_auto/v1694121780/sellers/12/qdghypfyp3p7es1mpja5.png" alt="Tostilocos Flaming Hot">
          <h3>Tostilocos Flaming Hot</h3>
          <p>Para los amantes del picante, ¡un toque extra con Flaming Hot!</p>
          <p class="precio">$55</p>
        </div>

        <div class="producto">
          <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQFoWlENfClskt4aTtPfI_Pvm-BZk-N-EvasA&s" alt="VasoLoco">
          <h3>VasoLoco</h3>
          <p>Un exquisito sabor en combinación de muchos ingredientes que disfrutarás como nunca.</p>
          <p class="precio">$40</p>
        </div>

        <div class="producto">
          <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTdjxAVr3jxp63Xy8LEh6tAe5eevwzEcqVs9A&s" alt="Gomitas">
          <h3>Gomitas</h3>
          <p>Un sabor dulce con un poco de amargo que resbalan por tu boca.</p>
          <p class="precio">$30</p>
        </div>
      </div>
    </section>

    <!-- ====== APARTADO: SOBRE NOSOTROS ====== -->
    <section id="sobre-nosotros">
      <h2>Sobre Nosotros</h2>
      <p>Somos Snack In, una empresa dedicada a ofrecer los mejores tostilocos en eventos escolares. Nos apasiona brindar una experiencia deliciosa y única con cada producto que servimos.</p>
    </section>

    <!-- ====== APARTADO: VISIÓN Y MISIÓN ====== -->
    <section id="vision-mision">
      <h2>Visión y Misión</h2>
      <p><strong>Misión:</strong> Nuestro objetivo es deleitar a nuestros clientes con botanas preparadas deliciosas, utilizando ingredientes de alta calidad, y ofreciendo una experiencia gastronomia satisfactoria. buscamos ser lideres en el mercado de botanas, comprometidos con la innovacion y la satisfaccion de nuestros clientes.</p>
      <p><strong>Visión:</strong> ser la marca lider en el mercado de botanas preparadas, reconocida por nuestra calidad, innovacion y compromiso, y ser la opcion preferida de nuestros cliente, generando experiencias culinarias inolvidables y construyendo relaciones duraderas con nuestra comunidad.</p>
    </section>

    <!-- ====== APARTADO: SOPORTE / CONTACTO ====== -->
    <section id="soporte" class="contacto">
      <h2>Soporte y Contacto</h2>
      <p>¿Tienes dudas o quieres hacer un pedido?</p>
      <p><strong>Teléfono:</strong> +52 624 171 4194</p>
      <p><strong>Email:</strong> emiliano.villag@institutobaldor.edu.mx</p>
    </section>
  </div>

  <!-- ====== PIE DE PÁGINA ====== -->
  <footer>
    <p>&copy; 2025 Snack In. Todos los derechos reservados.</p>
  </footer>
</body>
</html>
