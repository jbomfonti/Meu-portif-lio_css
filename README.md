<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfólio - Júlia Bomfonti de Oliveira</title>
    <style>
      
        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f4f9;
            color: #333;
            line-height: 1.6;
        }

        header {
            background-color: #4a4e69;
            color: white;
            padding: 20px 0;
            text-align: center;
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 10px 0 0;
            display: flex;
            justify-content: center;
            gap: 20px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s ease;
        }

        nav ul li a:hover {
            color: #ffcc70;
        }

        
        .hero {
            background-color: #9a8c98;
            color: white;
            text-align: center;
            padding: 60px 20px;
        }

        .hero h2 {
            font-size: 2em;
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 1.2em;
        }

     
        section {
            max-width: 900px;
            margin: 40px auto;
            padding: 20px;
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        h2 {
            color: #22223b;
            border-bottom: 2px solid #9a8c98;
            padding-bottom: 10px;
        }

     
        .projetos ul {
            list-style: square;
            padding-left: 20px;
        }

   
        .contato form {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .contato input, .contato textarea {
            padding: 10px;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        .contato button {
            background-color: #4a4e69;
            color: white;
            border: none;
            padding: 10px;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .contato button:hover {
            background-color: #22223b;
        }


        footer {
            background-color: #4a4e69;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 40px;
            font-size: 0.9em;
        }

        footer a {
            color: #ffcc70;
            text-decoration: none;
            margin: 0 5px;
        }

        footer a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    
    <header>
        <h1>Júlia Bomfonti de Oliveira</h1>
        <nav>
            <ul>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#projetos">Projetos</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

   
    <section class="hero">
        <h2>Estudante de Análise e Desenvolvimento de Sistemas</h2>
        <p>Interessada em tecnologia, design e inovação.</p>
    </section>

    <section id="sobre">
        <h2>Sobre Mim</h2>
        <p>Gosto de aprender coisas novas e aplicar meus conhecimentos em projetos práticos. Tenho interesse em programação, design digital e soluções criativas que possam ajudar no dia a dia.</p>
        <p>Minhas principais habilidades incluem: lógica de programação, HTML, trabalho em equipe e vontade de aprender sempre.</p>
    </section>

    <section id="projetos" class="projetos">
        <h2>Projetos</h2>
        <ul>
          <li>
           <h3>Site Pessoal</h3>
            Criação de uma página simples em HTML para apresentar meu perfil.
          </li>
            <h3>Trabalho em Grupo</h3>
        <p>Participação em projeto acadêmico focado em sustentabilidade e tecnologia.</p>
         </li>
        </ul>
    </section>
    <section id="contato" class="contato">
        <h2>Contato</h2>
        <p>Email: <a href="mailto:julia.bomfonti2004@gmail.com">julia.bomfonti2004@gmail.com</a></p>
        <form>
            <input type="text" placeholder="Seu nome" required>
            <input type="email" placeholder="Seu e-mail" required>
            <textarea rows="4" placeholder="Sua mensagem" required></textarea>
            <button type="submit">Enviar</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2025 Júlia Bomfonti de Oliveira. Todos os direitos reservados.</p>
        <p>Me siga no 
            <a href="https://www.instagram.com/juliabomf/">Instagram</a>
            <a href="https://www.linkedin.com/in/j%C3%BAlia-bomfonti-de-oliveira-bbb83b309/">LinkedIn</a> 
            <a href="https://github.com/jbomfonti">GitHub</a> 
        </p>
    </footer>
</body>
</html>
