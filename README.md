# CSSLearning
<!-- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>HTML Practice Tasks</title>
  <link rel="stylesheet" href="style.css">
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    h1{
      color: green;
      border: 4px solid black;  
      padding: 30px;
      margin: 30px;
      border-radius: 20px;
      position: relative;
      top: 20px;
      right: 20px;
    }
    .listun {
      list-style-type: square;
    }
    h2 {
      color: blue;
    }
    h3 {
      color: purple;
    } 
    #12 {
      color: orange;
    }
    * {
      margin: 5px;
      background-color: lightgray;
    }
  </style>
</head>
<body>

  <!-- Module 1: Introduction to HTML -->
  <h2>Module 1: Introduction</h2>
  <h3>Task 3</h3>
  <h1>Welcome to HTML</h1>

  <!-- Module 2: Headings and Paragraphs -->
  <h2>Module 2: Headings & Paragraphs</h2>
  <h3 style="color: red;">Task 5</h3>
  <h1>Heading 1</h1>
  <h2>Heading 2</h2>
  <h3>Heading 3</h3>
  <h4>Heading 4</h4>
  <h5>Heading 5</h5>
  <h6>Heading 6</h6>

  <h3>Task 6</h3>
  <p>I am learning HTML.</p>
  <p>I study Computer Science.</p>
  <p id="12">I enjoy coding.</p>

  <h3>Task 7–9</h3>
  <p>Name<br>College<br>Department</p>
  <hr>

  <!-- Module 3: Text Formatting -->
  <h2>Module 3: Text Formatting</h2>
  <p><b style="color: blue;">Bold</b> <i>Italic</i> <u>Underline</u></p>
  <p>a<sup>2</sup>+b<sup>2</sup>=c<sup>2</sup></p>
  <p>H<sub>2</sub>O</p>
  <p><del>WrongWord</del></p>
  <p><mark>Highlighted</mark></p>
  <p id="12"><strong>This is important</strong></p>

  <!-- Module 4: Lists -->
  <h2>Module 4: Lists</h2>
  <ul class="listun">
    <li>C</li><li>Java</li><li>Python</li><li>HTML</li><li>CSS</li>
  </ul>
  <ol>
    <li>Math</li><li>Physics</li><li>Chemistry</li><li>Biology</li><li>English</li>
  </ol>
  <ul>
    <li>Frontend
      <ul><li>HTML</li><li>CSS</li></ul>
    </li>
    <li>Backend
      <ul><li>NodeJS</li><li>Python</li></ul>
    </li>
  </ul>
  <dl>
    <dt>HTML</dt><dd>Markup Language</dd>
    <dt>CSS</dt><dd>Styling</dd>
    <dt>JavaScript</dt><dd>Scripting</dd>
  </dl>

  <!-- Module 5: Links -->
  <h2>Module 5: Links</h2>
  <a href="https://www.google.com">Google</a><br>
  <a href="https://www.google.com" target="_blank">Google (new tab)</a><br>
  <a href="https://www.youtube.com">YouTube</a> |
  <a href="https://github.com">GitHub</a><br>
  <a href="mailto:test@example.com">Send Email</a><br>
  <a href="tel:+919876543210">Call Phone</a><br>
  <a href="#bottom">Go to Bottom</a>

  <!-- Module 6: Images -->
  <h2>Module 6: Images</h2>
  <img src="image1.jpg" alt="Sample" width="200" height="150"><br>
  <img src="image2.jpg" alt="Second" width="200" height="150"><br>
  <a href="https://example.com"><img src="image3.jpg" alt="Clickable"></a>

  <!-- Module 7: Tables -->
  <h2>Module 7: Tables</h2>
  <table style="background-color: orange;" border="1">
    <tr mstyle="color:red"><th>ID</th><th>Name</th><th>Dept</th></tr>
    <tr mstyle="color:blue"><td>1</td><td>Alice</td><td>CSE</td></tr>
    <tr mstyle="color:blue"><td>2</td><td>Bob</td><td>ECE</td></tr>
    <tr mstyle="color:blue"><td colspan="2">Merged</td><td>IT</td></tr>
    <tr mstyle="color:blue"><td rowspan="2">Rowspan</td><td>Charlie</td><td>ME</td></tr>
    <tr mstyle="color:blue"><td>David</td><td>CE</td></tr>
  </table>

  <!-- Module 8: Forms -->
  <h2>Module 8: Forms</h2>
  <form>
    Name: <input type="text"><br>
    Email: <input type="email"><br>
    Phone: <input type="tel"><br>
    Password: <input type="password"><br>
    Gender: <input type="radio" name="g">Male <input type="radio" name="g">Female<br>
    Hobbies: <input type="checkbox">Reading <input type="checkbox">Sports<br>
    Department: <select><option>CSE</option><option>ECE</option></select><br>
    <textarea rows="3" cols="30"></textarea><br>
    <input type="submit"> <input type="reset"><br>
    Date: <input type="date"><br>
    Number: <input type="number"><br>
  </form>

  <!-- Module 9: Input Types -->
  <h2>Module 9: Input Types</h2>
  <input type="text"> <input type="password"> <input type="email">
  <input type="number"> <input type="date"> <input type="file"><br>
  <input type="color"> <input type="range">

  <!-- Module 10: Multimedia -->
  <h2>Module 10: Multimedia</h2>
  <audio src="audio.mp3"></audio><br>
  <audio controls><source src="audio.mp3" type="audio/mpeg"></audio><br>
  <video src="video.mp4" width="300" height="200"></video><br>
  <video controls width="300" height="200"><source src="video.mp4" type="video/mp4"></video><br>
  <iframe width="560" height="315" src="https://youtu.be/6hqduA_fUqE?si=Ec6WemZSBUwTCp3_"></iframe>

  <!-- Module 11: Semantic Tags -->
  <h2>Module 11: Semantic Tags</h2>
  <header>Header</header>
  <nav>Navigation</nav>
  <section>Section</section>
  <article>Article</article>
  <aside>Aside</aside>
  <footer>Footer</footer>

  <!-- Module 12: iframe -->
  <h2>Module 12: iframe</h2>
  <iframe src="https://maps.google.com" width="400" height="300"></iframe><br>
  <iframe src="https://youtu.be/6hqduA_fUqE?si=Ec6WemZSBUwTCp3_" width="560" height="315" ></iframe><br>
  <iframe src="https://example.com" width="400" height="300"></iframe>

  <!-- Module 13: Entities -->
  <h2>Module 13: Entities</h2>
  <p>&copy; &reg; &#8377; &euro; &amp; &lt; &gt;</p>
  <p>😊 👍 ❤️</p>

  <!-- Module 18: Complete Web Page -->
  <h2>Module 18: Resume</h2>
  <h1>My Resume</h1>
  <p>Name: John Doe</p>
  <p>Email: john@example.com</p>
  <p>Education: B.Tech CSE</p>
  <p>Skills: HTML, CSS, JS</p>
  <p>Experience: Intern at XYZ</p>

  <p id="bottom">Bottom of Page</p>

  <!-- Module 19: Sample Paragraph -->
  <h2>Module 19: Sample Text Content</h2>
  <p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
    Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
    Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
    Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
    Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium totam rem aperiam.
  </p>
<p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
    Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
    Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
    Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
    Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium totam rem aperiam.
  </p>
  <p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
    Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
    Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
    Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
    Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium totam rem aperiam.
  </p>
</body>
</html> -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>CSS Practice Tasks</title>

  <!-- Part 2: Internal CSS -->
  <style>
    /* Task 6 */
    h1 { color: red; }
    p { color: blue; }

    /* Task 7 */
    .internal-paragraph {
      font-size: 18px;
      font-family: Arial;
    }

    /* Task 8 */
    h2 { color: green; }
    .colored { color: purple; }

    /* Task 9 */
    .login-form {
      background-color: lightgray;
      padding: 20px;
      width: 320px;
    }
    .login-form input {
      width: 300px;
      margin: 5px 0;
    }

    /* Task 10 */
    table.student {
      border: 2px solid black;
      background-color: #f0f0f0;
      padding: 10px;
    }

    /* Part 4: Selectors */
    /* Task 16 */
    h1 { color: red; }
    p { color: blue; }

    /* Task 17 */
    .highlight {
      background-color: yellow;
      color: black;
    }

    /* Task 18 */
    .card {
      border: 1px solid #333;
      padding: 10px;
      box-shadow: 2px 2px 5px gray;
      margin: 10px;
    }

    /* Task 19 */
    #title {
      color: darkblue;
      text-align: center;
    }

    /* Task 20 */
    #main-title { text-align: center; }
    .content { color: blue; }
    button { background-color: green; color: white; }
  </style>
</head>
<body>

  <!-- Part 1: Inline CSS -->
  <h1 style="color: blue;">Welcome to CSS</h1> <!-- Task 1 -->

  <p style="font-size:20px; color:green;">This is a styled paragraph.</p> <!-- Task 2 -->

  <button style="background-color:orange; color:white;">Click Me</button> <!-- Task 3 -->

  <h2 style="color:red;">Heading One</h2>
  <h2 style="color:green;">Heading Two</h2>
  <h2 style="color:purple;">Heading Three</h2> <!-- Task 4 -->

  <table border="1" style="background-color:yellow; text-align:center;">
    <tr><th>Name</th><th>Age</th></tr>
    <tr><td>Alice</td><td>20</td></tr>
    <tr><td>Bob</td><td>22</td></tr>
  </table> <!-- Task 5 -->

  <!-- Part 2: Internal CSS -->
  <h1>Internal CSS Heading</h1> <!-- Task 6 -->
  <p>Internal CSS Paragraph</p>

  <p class="internal-paragraph">Paragraph 1</p>
  <p class="internal-paragraph">Paragraph 2</p>
  <p class="internal-paragraph">Paragraph 3</p> <!-- Task 7 -->

  <h1>Heading with Internal CSS</h1>
  <h2>Subheading with Internal CSS</h2>
  <p class="colored">Paragraph with Internal CSS</p> <!-- Task 8 -->

  <form class="login-form"> <!-- Task 9 -->
    <h3>Login Form</h3>
    <input type="text" placeholder="Username"><br>
    <input type="password" placeholder="Password"><br>
    <input type="submit" value="Login">
  </form>

  <table class="student"> <!-- Task 10 -->
    <tr><th>ID</th><th>Name</th><th>Dept</th></tr>
    <tr><td>1</td><td>Alice</td><td>CSE</td></tr>
    <tr><td>2</td><td>Bob</td><td>ECE</td></tr>
  </table>

  <!-- Part 3: External CSS -->
  <!-- Task 11–15 would require a separate style.css file linked here -->
  <!-- Example: <link rel="stylesheet" href="style.css"> -->

  <!-- Part 4: Selectors -->
  <h1>Heading</h1> <!-- Task 16 -->
  <p>Paragraph</p>

  <p class="highlight">Highlighted text</p> <!-- Task 17 -->

  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <div class="card">Card 3</div> <!-- Task 18 -->

  <h1 id="title">Title with ID Selector</h1> <!-- Task 19 -->

  <h1 id="main-title">Main Title</h1>
  <p class="content">Content paragraph</p>
  <button>Styled Button</button> <!-- Task 20 -->

</body>
</html>
