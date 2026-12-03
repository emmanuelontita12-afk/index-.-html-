<!DOCTYPE html>
<html>
<head>
    <title>My Mood Checker</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: lightblue;
            padding: 50px;
        }

        h1 {
            color: darkblue;
        }

        button {
            padding: 15px;
            margin: 10px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <h1>Welcome to My Mood Checker 😊</h1>

    <p>How are you feeling today?</p>

    <button onclick="checkMood('Happy')">😊 Happy</button>

    <button onclick="checkMood('Sad')">😢 Sad</button>

    <button onclick="checkMood('Excited')">🤩 Excited</button>

    <h2 id="result"></h2>

    <script>
        function checkMood(mood) {
            document.getElementById("result").innerHTML =
                "You are feeling " + mood + " today!";
        }
    </script>

</body>
</html># index-.-html-
