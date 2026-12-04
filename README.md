
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ahnaf Tausif</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #ffffff;
    color: #111111;
    font-family: "Courier New", monospace;
    padding: 18px;
}

.container {
    width: 100%;
    font-size: 20px;
    line-height: 1.42;
    font-weight: 500;
}

.username {
    font-weight: bold;
    color: #111111;
}

.tree {
    white-space: pre;
}

.folder {
    color: #373b9b;
}

.file {
    color: #398447;
}

a {
    color: inherit;
    text-decoration: none;
}

a:active {
    opacity: 0.6;
}

@media (max-width: 480px) {
    body {
        padding: 16px;
    }

    .container {
        font-size: 17px;
        line-height: 1.45;
    }
}
</style>
</head>

<body>

<div class="container">

<div class="username">ahnaf tausif</div>
<div class="tree">│
├── <span class="folder">about me</span>
│   └── <a class="file" href="about.html">intro.txt</a>
│
├── <span class="folder">music</span>
│   └── <a class="file" href="music.html">music.txt</a>
│
├── <span class="folder">email</span>
│   └── <a class="file" href="mailto:your@email.com">contact.txt</a>
│
├── <span class="folder">socials</span>
│   └── <a class="file" href="socials.html">links.txt</a>
│
├── <span class="folder">linkedin</span>
│   └── <a class="file" href="linkedin.html">profile.txt</a>
│
└── <span class="folder">thoughts</span>
    └── <a class="file" href="thoughts.html">thoughts.txt</a>
</div>

</div>

</body>
</html>
