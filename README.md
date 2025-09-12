<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Baaza - Mobilidade Urbana</title>
  <!-- Fonte moderna -->
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    * {margin:0; padding:0; box-sizing:border-box; font-family: 'Montserrat', sans-serif;}
    body {background-color:#ffffff; color:#111111; line-height:1.6;}
    a {text-decoration:none; color:inherit;}

    header {display:flex; justify-content:space-between; align-items:center; padding:20px 50px; background-color:#ffffff; position:sticky; top:0; z-index:100; box-shadow:0 2px 5px rgba(0,0,0,0.1);}
    .logo {font-size:1.8em; font-weight:700; color:#7FFF00;}
    nav a {margin-left:25px; font-weight:600; transition:0.3s;}
    nav a:hover {color:#7FFF00;}
    .btn-primary {background-color:#FF0000; color:#fff; padding:10px 20px; border-radius:10px; font-weight:700; transition:0.3s;}
    .btn-primary:hover {background-color:#cc0000;}

    .hero {display:flex; flex-direction:column; justify-content:center; align-items:center; text-align:center; padding:100px 20px; background-color:#f0f8ff;}
    .hero h1 {font-size:2.8em; margin-bottom:20px;}
    .hero p {font-size:1.2em; margin-bottom:20px; max-width:600px;}
    .hero .support {margin-top:15px; font-weight:600; color:#111;}
    .hero img {width:150px; margin-top:20px;}

    section {padding:80px 20px; max-width:1200px; margin:0 auto;}
    h2 {font-size:2em; margin-bottom:30px; text-align:center; color:#111111;}
    .cards {display:flex; flex-wrap:wrap; gap:30px; justify-content:center;}
    .card {background:#f9f9f9; padding:30px; border-radius:15px; width:300px; box-shadow:0 4px 10px rgba(0,0,0,0.1); text-align:center; transition:0.3s;}
    .card:hover {transform:translateY(-5px); box-shadow:0 6px 15px rgba(0,0,0,0.15);}
    .card h3 {margin-bottom:15px; color:#7FFF00;}

    table {width:100%; border-collapse:collapse; margin-top:30px;}
    th, td {padding:15px; text-align:center; border-bottom:1px solid #ddd;}
    th {background-color:#7FFF00; color:#111; font-weight:700;}
    tr:hover {background-color:#f1f1f1;}

    form {max-width:600px; margin:0 auto; display:flex; flex-direction:column; gap:15px;}
    input, textarea {padding:15px; border-radius:10px; border:1px solid #ccc; width:100%;}
    input:focus, textarea:focus {outline:none; border-color:#7FFF00;}
    .btn-submit {background-color:#7FFF00; color:#111; font-weight:700; padding:15px; border-radius:10px; transition:0.3s;}
    .btn-submit:hover {background-color:#6acc00;}

    footer {background:#111; color:#fff; text-align:center; padding:40px 20px;}
    footer a {color:#7FFF00; margin:0 10px; font-weight:600;}
    footer img {margin-top:20px; width:120px;}

    @media(max-width:768px){
      .cards {flex-direction:column; align-items:center;}
      header {flex-direction:column; gap:15px;}
      nav a {margin-left:0;}
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">Baaza</div>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#motoristas">Motoristas</a>
      <a href="#clientes">Clientes</a>
      <a href="#contacto">Contacto</a>
      <a href="#download" class="btn-primary">Baixe o App</a>
    </nav>
  </header>
