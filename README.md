<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>One Movie Date? ❤️ | KING</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            background:
                radial-gradient(circle at top, #702D46 0%, transparent 55%),
                linear-gradient(135deg, #101A2B, #17243A, #241526);
            color: #F3E7D3;
            font-family: Georgia, serif;
            text-align: center;
            overflow-x: hidden;
        }

        /* MAIN PAGE */

        .page {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 25px 15px;
        }

        .card {
            width: 100%;
            max-width: 680px;
            padding: 30px 22px;
            background: rgba(23, 29, 46, 0.97);
            border: 1px solid #D6AD60;
            border-radius: 25px;
            box-shadow: 0 0 45px #D6AD6055;
            overflow: hidden;
        }

        .small {
            font-size: 12px;
            color: #D6AD60;
            letter-spacing: 3px;
        }

        h1 {
            color: #E8C77E;
            font-size: clamp(45px, 12vw, 75px);
            letter-spacing: 7px;
            text-shadow: 0 0 20px #D6AD60;
            margin: 20px 0;
        }

        h2 {
            color: #E8C77E;
            font-size: 24px;
        }

        p {
            color: #F3E7D3;
            line-height: 1.8;
        }

        .poster {
            font-size: 55px;
            margin: 18px;
            animation: float 3s infinite ease-in-out;
        }

        @keyframes float {
            50% {
                transform: translateY(-12px);
            }
        }

        .gold-line {
            width: 70%;
            height: 1px;
            margin: 20px auto;
            background: linear-gradient(90deg,
                    transparent,
                    #D6AD60,
                    transparent);
        }

        .gold {
            color: #E8C77E;
        }

        /* FIRST PAGE SRK PHOTOS */

        .srk-gallery {
            display: flex;
            justify-content: center;
            gap: 14px;
            flex-wrap: wrap;
            margin: 25px auto;
        }

        .srk-gallery img {
            width: 43%;
            max-width: 225px;
            height: 230px;
            object-fit: cover;
            border: 3px solid #D6AD60;
            border-radius: 17px;
            box-shadow: 0 0 22px #D6AD6066;
            transition: .3s;
        }

        .srk-gallery img:hover {
            transform: scale(1.05);
        }

        /* BUTTONS */

        button {
            padding: 14px 27px;
            margin: 12px 7px;
            border: none;
            border-radius: 40px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: .25s;
        }

        button:hover {
            transform: scale(1.08);
        }

        #yes {
            background: linear-gradient(135deg, #F3E7D3, #D6AD60);
            color: #17243A;
            box-shadow: 0 0 20px #D6AD60;
        }

        #no {
            background: #702D46;
            border: 1px solid #D6AD60;
            color: white;
            position: relative;
        }

        /* SECOND SCREEN */

        #movieScreen {
            display: none;
        }

        /* AUTOMATIC SRK SIGNATURE PHOTO GALLERY */

        .moves-gallery {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 14px;
            margin: 25px auto;
            animation: appear 1s ease;
        }

        .moves-gallery img {
            width: 100%;
            height: 190px;
            object-fit: cover;
            border: 2px solid #D6AD60;
            border-radius: 15px;
            box-shadow: 0 0 18px #D6AD6055;
            transition: .3s;
        }

        .moves-gallery img:hover {
            transform: scale(1.04);
        }

        .move-caption {
            color: #E8C77E;
            font-size: 13px;
            margin-top: 9px;
            line-height: 1.5;
        }

        /* FINAL THANK YOU */

        #thankyou {
            display: none;
            animation: appear 1.5s ease;
        }

        @keyframes appear {
            from {
                opacity: 0;
                transform: translateY(25px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* FLOATING HEARTS */

        .heart {
            position: fixed;
            bottom: -30px;
            pointer-events: none;
            animation: rise 5s linear forwards;
            z-index: 20;
        }

        @keyframes rise {
            to {
                transform: translateY(-110vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* MOBILE RESPONSIVE */

        @media(max-width: 480px) {

            .card {
                padding: 25px 15px;
            }

            .srk-gallery img {
                height: 175px;
                width: 43%;
            }

            .moves-gallery img {
                height: 145px;
            }

            h2 {
                font-size: 21px;
            }

            button {
                padding: 13px 22px;
                font-size: 14px;
            }
        }
    </style>
</head>

<body>

    <!-- ================================= -->
    <!-- FIRST SCREEN - MOVIE INVITATION -->
    <!-- ================================= -->

    <div class="page" id="firstScreen">

        <div class="card">

            <div class="small">
                ✦ A SPECIAL INVITATION ✦
            </div>

            <h1>KING</h1>

            <div class="poster">🎬 ❤️ 🍿</div>

            <div class="gold-line"></div>

            <h2>Hey Beautiful! ✨</h2>

            <p>
                I have a little question for you...<br>
                And I hope your answer makes my day!
            </p>

            <!-- SRK PHOTOS -->

            <div class="srk-gallery">

                <img src="https://upload.wikimedia.org/wikipedia/commons/a/a1/Shahrukhkhan.jpg"
                    alt="Shah Rukh Khan portrait" loading="eager">

                <img src="https://upload.wikimedia.org/wikipedia/commons/c/c5/Shahrukh.jpg" alt="Shah Rukh Khan"
                    loading="eager">

            </div>

            <div class="gold-line"></div>

            <h2>
                Will you come with me<br>
                for a movie date to watch KING? ❤️
            </h2>

            <p>
                Two tickets, popcorn and unlimited memories!
            </p>

            <button id="yes" onclick="acceptDate()">
                YES! ❤️
            </button>

            <button id="no">
                NO 🙈
            </button>

            <div class="gold-line"></div>

            <p class="small">
                CHOOSE WISELY 😉
            </p>

        </div>

    </div>


    <!-- ================================= -->
    <!-- SECOND SCREEN - SRK SURPRISE -->
    <!-- ================================= -->

    <div class="page" id="movieScreen">

        <div class="card">

            <div class="small">
                ✦ YOU SAID YES! ✦
            </div>

            <h1>YAYYYY! ❤️</h1>

            <h2>
                But wait... one Bollywood surprise! 🎥
            </h2>

            <p>
                Before our KING movie date,<br>
                let's celebrate the legendary SRK!
            </p>

            <h2 class="gold">
                RAJ ❤️ SIMRAN
            </h2>

            <div class="gold-line"></div>

            <!-- SRK SIGNATURE MOVES - AUTOMATICALLY VISIBLE -->

            <h2 class="gold">
                KING KHAN'S SIGNATURE MOVES 👑
            </h2>

            <p>
                Because nobody does romance like SRK! ❤️
            </p>

            <div class="moves-gallery" id="movesGallery">

                <div>

                    <img src="https://filmfare.wwmindia.com/content/2018/jun/yji1529936510.jpg"
                        alt="Shah Rukh Khan iconic open arms pose" loading="eager">

                    <div class="move-caption">
                        THE KING'S OPEN ARMS ❤️
                    </div>

                </div>

                <div>

                    <img src="https://assets.telegraphindia.com/telegraph/2023/Jun/1686543787_srk-pose.jpg"
                        alt="Shah Rukh Khan romantic pose" loading="eager">

                    <div class="move-caption">
                        THE ROMANTIC KING 👑
                    </div>

                </div>

            </div>

            <div class="gold-line"></div>

            <p>
                Some love stories are legendary.<br>
                Some movie dates become beautiful memories. ❤️
            </p>

            <!-- FINISH BUTTON -->

            <button id="finish" onclick="finishDate()">
                I'M READY! 💖
            </button>


            <!-- ================================= -->
            <!-- FINAL THANK YOU SCREEN -->
            <!-- ================================= -->

            <div id="thankyou">

                <h1 style="font-size:45px">
                    THANK YOU! ❤️
                </h1>

                <div style="font-size:65px">
                    🚂 💕 🎬
                </div>

                <h2>
                    Thank you for accepting<br>
                    my movie date!
                </h2>

                <p>
                    Just like Raj waited for Simran,<br>
                    I'm excited for our special movie date! 🥰
                </p>

                <h2 class="gold">
                    KING + YOU + ME = PERFECT DAY! 🍿
                </h2>

                <p>
                    Let's make some unforgettable memories! ✨
                </p>

                <div class="gold-line"></div>

                <div class="small">
                    MADE WITH LOTS OF LOVE ❤️
                </div>

            </div>

        </div>

    </div>


    <!-- ================================= -->
    <!-- JAVASCRIPT -->
    <!-- ================================= -->

    <script>

        // NO BUTTON RUNS AWAY

        const noButton = document.getElementById("no");

        function moveNoButton() {

            const maxX =
                Math.max(10, window.innerWidth - noButton.offsetWidth - 20);

            const maxY =
                Math.max(10, window.innerHeight - noButton.offsetHeight - 20);

            noButton.style.position = "fixed";

            noButton.style.left =
                Math.max(10, Math.random() * maxX) + "px";

            noButton.style.top =
                Math.max(10, Math.random() * maxY) + "px";
        }

        noButton.addEventListener("mouseenter", moveNoButton);

        noButton.addEventListener("touchstart", function (e) {

            e.preventDefault();

            moveNoButton();

        });


        // YES BUTTON

        function acceptDate() {

            document.getElementById("firstScreen").style.display = "none";

            document.getElementById("movieScreen").style.display = "flex";

            window.scrollTo(0, 0);

            createHearts();
        }


        // FINISH BUTTON

        function finishDate() {

            // Hide the SRK photo gallery

            document.getElementById("movesGallery").style.display = "none";

            // Show final thank-you message

            document.getElementById("thankyou").style.display = "block";

            // Hide finish button

            document.getElementById("finish").style.display = "none";

            window.scrollTo(0, 0);

            createHearts();
        }


        // FLOATING HEARTS

        function createHearts() {

            const emojis = [
                "❤️",
                "💖",
                "💕",
                "✨",
                "🥰",
                "💗"
            ];

            for (let i = 0; i < 45; i++) {

                setTimeout(() => {

                    let heart = document.createElement("div");

                    heart.className = "heart";

                    heart.innerHTML =
                        emojis[Math.floor(Math.random() * emojis.length)];

                    heart.style.left =
                        Math.random() * 100 + "vw";

                    heart.style.fontSize =
                        (20 + Math.random() * 25) + "px";

                    document.body.appendChild(heart);

                    setTimeout(() => {
                        heart.remove();
                    }, 5000);

                }, i * 100);

            }

        }

    </script>

</body>

</html>
