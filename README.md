# HTML
# just for fun
# Just for study or revision of basic HTML 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Practice Examples</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; line-height: 1.6; }
        h1, h2 { color: #2c3e50; }
        table, th, td { border: 1px solid black; border-collapse: collapse; padding: 8px; }
        canvas { border: 1px solid black; }
    </style>
</head>
<body>

    <h1>Beginner to Advanced HTML Examples</h1>

    <!-- Beginner Level -->
    <h2>1. Basic Headings & Paragraphs</h2>
    <h3>This is a Heading 3</h3>
    <p>This is a simple paragraph with <strong>bold</strong> and <em>italic</em> text.</p>

    <h2>2. Links & Images</h2>
    <a href="https://www.example.com" target="_blank">Visit Example.com</a><br>
    <img src="https://via.placeholder.com/150" alt="Placeholder Image">

    <h2>3. Lists</h2>
    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
    </ul>
    <ol>
        <li>First</li>
        <li>Second</li>
        <li>Third</li>
    </ol>

    <!-- Intermediate Level -->
    <h2>4. Table Example</h2>
    <table>
        <tr>
            <th>Name</th><th>Age</th><th>Country</th>
        </tr>
        <tr>
            <td>Alice</td><td>25</td><td>USA</td>
        </tr>
        <tr>
            <td>Bob</td><td>30</td><td>India</td>
        </tr>
    </table>

    <h2>5. Forms</h2>
    <form>
        <label for="name">Name:</label>
        <input type="text" id="name"><br><br>
        <label for="email">Email:</label>
        <input type="email" id="email"><br><br>
        <input type="submit" value="Submit">
    </form>

    <h2>6. Semantic HTML</h2>
    <header><h3>Website Header</h3></header>
    <nav>Navigation Menu</nav>
    <main>Main Content Area</main>
    <footer>Website Footer</footer>

    <!-- Advanced Level -->
    <h2>7. Video & Audio</h2>
    <video controls width="300">
        <source src="sample.mp4" type="video/mp4">
    </video>
    <audio controls>
        <source src="sample.mp3" type="audio/mpeg">
    </audio>

    <h2>8. Canvas Drawing</h2>
    <canvas id="myCanvas" width="200" height="100"></canvas>
    <script>
        let c = document.getElementById("myCanvas");
        let ctx = c.getContext("2d");
        ctx.fillStyle = "red";
        ctx.fillRect(20, 20, 150, 50);
    </script>

    <h2>9. Local Storage Example</h2>
    <input type="text" id="noteInput" placeholder="Write something...">
    <button onclick="saveNote()">Save Note</button>
    <button onclick="loadNote()">Load Note</button>
    <p id="noteDisplay"></p>
    <script>
        function saveNote() {
            localStorage.setItem("note", document.getElementById("noteInput").value);
            alert("Note Saved!");
        }
        function loadNote() {
            document.getElementById("noteDisplay").innerText = localStorage.getItem("note") || "No note found.";
        }
    </script>

</body>
</html>
