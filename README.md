

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Referencia</title>
</head>
<body>

    <header>
        <h1>Logo/Título</h1>
        <nav>
            <a href="#">Home</a>
            <a href="#">Sobre</a>
        </nav>
        <nav>
            <a href="./index.html">Home</a>
            <a href="./sobre.html">Sobre</a>
        </nav>
    </header>

    <main>
        <h1>Titulo</h1>
        <p>Paragrafo</p>
        <img src="" alt="imagem de um gato" width="350">

        <!-- vídeo local -->
        <video width="350" controls>
            <source src="video.mp4" type="video/mp4">
        </video>

        <!-- vídeo do youtube/drive (iframe) -->
        <iframe 
            width="560" 
            height="315" 
            src="https://www.youtube.com/embed/ID_DO_VIDEO" 
            allowfullscreen>
        </iframe>
        <ol>
            <li>Item 1</li>
        </ol>

        <ul>
            <li>Item 1</li>
        </ul>

        <a href="">Link</a>

        <!-- tag utilizada em blogs e notícias -->
        <article>
            <p>Conteúdo do artigo...</p>

            <!-- conteúdo secundário relacionado ao artigo -->
            <aside>
                <p>Curiosidade: foi Francisca de Melo Palheta quem trouxe as primeiras mudas.</p>
            </aside>
        </article>

        <section class="tabela">
            <table>
                <!-- cabeçalho -->
                <thead>
                    <!-- linha -->
                    <tr>
                        <!-- células de cabeçalho -->
                        <th>Coluna 1</th>
                        <th>Coluna 2</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <!-- dados da tabela -->
                        <td>Linha 1, Coluna 1</td>
                        <td>Linha 1, Coluna 2</td>
                    </tr>
                </tbody>
            </table>
        </section>

        <!-- o elemento "action" define o destino dos dados e o "method" define o método HTTP -->
        <form action="" method="">

            <!-- antecede o campo de entrada, indicando que o usuário deve fornecer seu nome. -->
            <label for="nome">Nome:</label>
            <input type="text" id="nome" name="nome" placeholder="Digite seu nome" required>

            <label for="email">Email:</label>
            <input type="email" id="email" name="email" placeholder="Digite seu email" required>

            <label for="password">Senha:</label>
            <input type="password" id="password" name="password" placeholder="Digite sua senha" required>

            <div>
                <label for="mensagem">Mensagem:</label>
                <!-- permite que o usuário digite uma mensagem mais longa, como um comentário ou feedback. -->
                <textarea id="mensagem" name="mensagem" placeholder="Digite sua mensagem"></textarea>
            </div>

            <div>
                <label for="genero">Gênero:</label>
                <!-- permite que o usuário selecione uma opção entre as disponíveis. -->
                <select id="genero" name="genero">
                    <option value="">Selecione</option>
                    <option value="masculino">Masculino</option>
                </select>
            </div>

            <div>
                <label>Interesses (checkbox):</label>
                <input type="checkbox" id="interesse1" name="interesses" value="tecnologia">
                <label for="interesse1">Tecnologia</label>
            </div>

            <div>
                <input type="radio" id="opcao1" name="escolha" value="opcao1">
                <label for="opcao1">Opção 1</label>
            </div>

            <div>
                <!-- usuário digita e vê sugestões filtradas (ou clica na seta para ver todas) -->
                <label for="estados">Escolha um estado:</label>
                <input type="text" id="estados" list="lista-estados" placeholder="Digite ou selecione">
                <datalist id="lista-estados">
                    <option value="São Paulo">
                    <option value="Rio de Janeiro">
                </datalist>
            </div>

            <input type="submit" value="Enviar">
        </form>
    </main>

    <!-- conteúdo secundário relacionado à página toda -->
    <aside>
        <h3>Widget</h3>
        <p>Conteúdo complementar...</p>
    </aside>

    <footer>
        <p>&copy; 2026 - Todos os direitos reservados</p>
    </footer>

</body>
</html>
```
