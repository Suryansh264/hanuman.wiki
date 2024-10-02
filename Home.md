Welcome to the hanuman wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guess the Number Game</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            text-align: center;
            padding: 50px;
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            display: inline-block;
        }
        input[type="number"] {
            padding: 10px;
            width: 100px;
            margin: 10px 0;
        }
        button {
            padding: 10px 20px;
            cursor: pointer;
        }
        .message {
            margin-top: 20px;
            font-size: 1.2em;
            color: #333;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Guess the Number!</h1>
        <p>I'm thinking of a number between 1 and 100.</p>
        <input type="number" id="guess" placeholder="Your guess" min="1" max="100">
        <button onclick="checkGuess()">Guess</button>
        <div class="message" id="message"></div>
        <button onclick="resetGame()" style="display:none;" id="resetButton">Play Again</button>
    </div>

    <script>
        let randomNumber = Math.floor(Math.random() * 100) + 1;
        let attempts = 0;

        function checkGuess() {
            const guess = Number(document.getElementById('guess').value);
            const messageDiv = document.getElementById('message');
            attempts++;

            if (guess === randomNumber) {
                messageDiv.innerHTML = `Congratulations! You guessed the number ${randomNumber} in ${attempts} attempts.`;
                document.getElementById('resetButton').style.display = 'inline';
            } else if (guess < randomNumber) {
                messageDiv.innerHTML = 'Too low! Try again.';
            } else {
                messageDiv.innerHTML = 'Too high! Try again.';
            }

            document.getElementById('guess').value = '';
        }

        function resetGame() {
            randomNumber = Math.floor(Math.random() * 100) + 1;
            attempts = 0;
            document.getElementById('message').innerHTML = '';
            document.getElementById('resetButton').style.display = 'none';
            document.getElementById('guess').value = '';
        }
    </script>

</body>
</html>
