
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Virtual Art Gallery</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background: #f5f3ef;
    color: #252525;
    overflow-x: hidden;
}

/* HEADER */

header {
    text-align: center;
    padding: 35px 20px 25px;
    border-bottom: 1px solid #dedbd5;
}

header h1 {
    font-size: 38px;
    font-weight: normal;
    letter-spacing: 5px;
    text-transform: uppercase;
}

header p {
    margin-top: 12px;
    font-family: Arial, sans-serif;
    font-size: 12px;
    letter-spacing: 3px;
    color: #777;
}

/* GALLERY */

.gallery {
    max-width: 950px;
    margin: 35px auto;
    padding: 0 20px;
    text-align: center;
}

.gallery-label {
    font-family: Arial, sans-serif;
    font-size: 11px;
    letter-spacing: 3px;
    color: #888;
    margin-bottom: 25px;
}

.viewport {
    overflow: hidden;
    cursor: grab;
    touch-action: pan-y;
}

.viewport:active {
    cursor: grabbing;
}

.track {
    display: flex;
    transition: transform 0.5s ease;
}

.canvas-slide {
    min-width: 100%;
    padding: 10px 35px 20px;
}

.canvas {
    width: 100%;
    height: 430px;
    background: #fff;
    border: 12px solid white;
    box-shadow: 0 5px 25px rgba(0,0,0,0.12);
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
}

.canvas img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    display: none;
    pointer-events: none;
}

.empty-message {
    color: #b8b4ad;
    font-family: Arial, sans-serif;
    font-size: 13px;
    letter-spacing: 2px;
    line-height: 2;
}

.empty-message span {
    display: block;
    font-size: 35px;
    margin-bottom: 10px;
}

.upload-label {
    display: inline-block;
    margin-top: 22px;
    padding: 11px 25px;
    border: 1px solid #aaa49b;
    cursor: pointer;
    font-family: Arial, sans-serif;
    font-size: 11px;
    letter-spacing: 2px;
    transition: 0.3s;
}

.upload-label:hover {
    background: #252525;
    color: white;
}

input[type="file"] {
    display: none;
}

/* CAPTION */

.caption {
    width: 80%;
    max-width: 500px;
    display: block;
    margin: 20px auto 0;
    padding: 12px;
    border: none;
    border-bottom: 1px solid #c8c3bb;
    background: transparent;
    text-align: center;
    font-family: Georgia, serif;
    font-size: 16px;
    outline: none;
    resize: none;
}

.caption::placeholder {
    color: #aaa49b;
    font-style: italic;
}

/* NAVIGATION */

.navigation {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 45px;
    margin-top: 35px;
}

.arrow {
    background: none;
    border: 1px solid #bbb5ab;
    width: 45px;
    height: 45px;
    border-radius: 50%;
    font-size: 22px;
    cursor: pointer;
    transition: 0.3s;
}

.arrow:hover {
    background: #252525;
    color: white;
    border-color: #252525;
}

.counter {
    font-family: Arial, sans-serif;
    font-size: 12px;
    letter-spacing: 3px;
    color: #777;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 35px 15px;
    margin-top: 50px;
    border-top: 1px solid #dedbd5;
    font-family: Arial, sans-serif;
    font-size: 10px;
    letter-spacing: 3px;
    color: #999;
}

@media(max-width: 600px) {
    header h1 {
        font-size: 25px;
    }

    .canvas {
        height: 300px;
    }

    .canvas-slide {
        padding: 10px 8px 20px;
    }

    .navigation {
        gap: 25px;
    }
}
</style>
</head>

<body>

<header>
    <h1>The Virtual Gallery</h1>
    <p>A SPACE FOR YOUR CREATIVITY</p>
</header>

<main class="gallery">

    <div class="gallery-label">
        EXPLORE THE COLLECTION
    </div>

    <div class="viewport" id="viewport">
        <div class="track" id="track">

            <!-- SIX CANVASES -->
            <script>
            for (let i = 1; i <= 6; i++) {
                document.write(`
                    <div class="canvas-slide">

                        <div class="canvas">

                            <div class="empty-message" id="empty${i}">
                                <span>＋</span>
                                YOUR ARTWORK GOES HERE
                            </div>

                            <img id="image${i}" alt="Artwork ${i}">

                        </div>

                        <label class="upload-label"
                               for="upload${i}">
                            + ADD YOUR ARTWORK
                        </label>

                        <input
                            type="file"
                            id="upload${i}"
                            accept="image/*"
                            onchange="uploadImage(event, ${i})"
                        >

                        <textarea
                            class="caption"
                            placeholder="Write a caption for your artwork..."
                            rows="2"
                        ></textarea>

                    </div>
                `);
            }
            </script>

        </div>
    </div>

    <!-- ARROW BUTTONS -->

    <div class="navigation">

        <button class="arrow" onclick="move(-1)">
            &#8592;
        </button>

        <div class="counter" id="counter">
            01 / 06
        </div>

        <button class="arrow" onclick="move(1)">
            &#8594;
        </button>

    </div>

</main>

<footer>
    THE VIRTUAL GALLERY · YOUR ART · YOUR SPACE
</footer>

<script>

// CURRENT CANVAS

let current = 0;
const total = 6;

const track = document.getElementById("track");
const counter = document.getElementById("counter");

// SWITCH CANVASES

function updateGallery() {
    track.style.transform =
        `translateX(-${current * 100}%)`;

    counter.textContent =
        String(current + 1).padStart(2, "0")
        + " / 06";
}

function move(direction) {
    current = (current + direction + total) % total;
    updateGallery();
}

// UPLOAD IMAGES

function uploadImage(event, number) {
    const file = event.target.files[0];

    if (!file) return;

    if (!file.type.startsWith("image/")) {
        alert("Please choose an image file.");
        return;
    }

    const image = document.getElementById("image" + number);
    const empty = document.getElementById("empty" + number);

    image.src = URL.createObjectURL(file);
    image.style.display = "block";
    empty.style.display = "none";
}

// MOUSE DRAG AND TOUCH SWIPE

const viewport = document.getElementById("viewport");

let startX = 0;
let dragging = false;
let moved = false;

viewport.addEventListener("pointerdown", (e) => {
    if (e.target.closest("textarea, label, input")) return;

    startX = e.clientX;
    dragging = true;
    moved = false;
});

viewport.addEventListener("pointermove", (e) => {
    if (!dragging) return;

    if (Math.abs(e.clientX - startX) > 10) {
        moved = true;
    }
});

viewport.addEventListener("pointerup", (e) => {
    if (!dragging) return;

    let distance = e.clientX - startX;

    if (Math.abs(distance) > 50) {
        move(distance < 0 ? 1 : -1);
    }

    dragging = false;
});

viewport.addEventListener("pointercancel", () => {
    dragging = false;
});

// KEYBOARD NAVIGATION

document.addEventListener("keydown", (e) => {
    if (e.target.matches("textarea, input")) return;

    if (e.key === "ArrowRight") move(1);
    if (e.key === "ArrowLeft") move(-1);
});

</script>

</body>
</html>
