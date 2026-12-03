
<!DOCTYPE html>
<html>
<head>
    <title>Animated Traffic Light</title>

    <style>
        body {
            background: #e8f0f5;
            text-align: center;
            font-family: Arial, sans-serif;
        }

        h2 {
            margin-top: 30px;
        }

        .timer {
            font-size: 30px;
            font-weight: bold;
            color: #222;
            background: white;
            display: inline-block;
            padding: 12px 25px;
            border-radius: 10px;
            margin-top: 20px;
            box-shadow: 0 3px 10px #aaa;
        }

        .traffic {
            width: 120px;
            background: #171717;
            padding: 15px;
            border-radius: 18px;
            margin: 30px auto 0;
            box-shadow: 0 5px 15px #555;
        }

        .light {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            margin: 12px auto;
            background: #444;
        }

        .red.active {
            background: red;
            box-shadow: 0 0 25px red;
        }

        .yellow.active {
            background: yellow;
            box-shadow: 0 0 25px yellow;
        }

        .green.active {
            background: lime;
            box-shadow: 0 0 25px lime;
        }

        /* Stand */
        .stand {
            width: 22px;
            height: 180px;
            background: linear-gradient(
                to right, #555, #999, #444
            );
            margin: 0 auto;
        }

        /* Base */
        .base {
            width: 150px;
            height: 18px;
            background: #333;
            border-radius: 10px;
            margin: 0 auto;
        }

        .status {
            font-size: 22px;
            font-weight: bold;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h2>Animated Traffic Light</h2>

    <div class="timer">
        Time Left: <span id="countdown">5</span> sec
    </div>

    <div class="traffic">
        <div class="light red"></div>
        <div class="light yellow"></div>
        <div class="light green"></div>
    </div>

    <div class="stand"></div>
    <div class="base"></div>

    <div class="status" id="status">
        RED - STOP
    </div>

    <script>
        const lights = [
            {
                name: "red",
                message: "RED - STOP",
                duration: 5
            },
            {
                name: "yellow",
                message: "YELLOW - WAIT",
                duration: 5
            },
            {
                name: "green",
                message: "GREEN - GO",
                duration: 5
            }
        ];

        let current = 0;
        let remaining = lights[current].duration;

        const countdown =
            document.getElementById("countdown");

        const status =
            document.getElementById("status");

        const elements = {
            red: document.querySelector(".red"),
            yellow: document.querySelector(".yellow"),
            green: document.querySelector(".green")
        };

        function changeLight() {
            Object.values(elements).forEach(light => {
                light.classList.remove("active");
            });

            const light = lights[current];

            elements[light.name].classList.add("active");

            status.textContent = light.message;
            remaining = light.duration;
            countdown.textContent = remaining;
        }

        changeLight();

        setInterval(() => {
            remaining--;

            if (remaining <= 0) {
                current = (current + 1) % lights.length;
                changeLight();
            } else {
                countdown.textContent = remaining;
            }

        }, 1000);

    </script>

</body>
</html>
