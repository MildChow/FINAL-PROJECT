<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Canvas Art Studio</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background: #151515;
    color: rgb(125, 105, 255);
    font-family: Arial, sans-serif;
    padding: 25px;
}

header {
    text-align: center;
    margin-bottom: 30px;
}

header h1 {
    font-size: 32px;
    margin-bottom: 8px;
}

header p {
    color: #aaa;
}

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 25px;
    max-width: 1450px;
    margin: auto;
}

.card {
    background: #242424;
    padding: 15px;
    border-radius: 13px;
    border: 1px solid #393939;
}

.card h3 {
    margin-bottom: 12px;
}

.artboard {
    width: 100%;
    aspect-ratio: 4 / 3;
    background: rgb(93, 85, 211);
    position: relative;
    overflow: hidden;
    border-radius: 5px;
    border: 1px solid #555;
}

.layer {
    position: absolute;
    width: 130px;
    height: 130px;
    object-fit: contain;
    cursor: grab;
    transform-origin: center;
    user-select: none;
    touch-action: none;
}

.layer.selected {
    outline: 2px dashed #706cff;
}

.text-layer {
    position: absolute;
    min-width: 50px;
    padding: 4px;
    cursor: grab;
    user-select: none;
    touch-action: none;
    white-space: pre-wrap;
    transform-origin: center;
}

.text-layer.selected {
    outline: 2px dashed #706cff;
}

.controls {
    display: flex;
    flex-wrap: wrap;
    gap: 7px;
    margin-top: 12px;
}

button, .upload {
    background: #414141;
    color: white;
    border: none;
    padding: 9px 11px;
    border-radius: 7px;
    cursor: pointer;
    font-size: 12px;
}

button:hover, .upload:hover {
    background: #606060;
}

.upload {
    background: #6965ef;
}

input[type=file] {
    display: none;
}

input[type=color] {
    width: 36px;
    height: 32px;
    border: none;
    background: transparent;
    cursor: pointer;
}

input[type=range] {
    width: 100%;
    accent-color: #716dff;
}

.tool-panel {
    margin-top: 13px;
    padding: 11px;
    background: #303030;
    border-radius: 8px;
}

.tool-panel label {
    display: block;
    font-size: 12px;
    color: #ccc;
    margin-bottom: 7px;
}

.tool-panel input[type=range] {
    margin-bottom: 10px;
}

.tool-panel input[type=number],
.tool-panel input[type=text] {
    width: 100%;
    padding: 8px;
    background: #191919;
    border: 1px solid #555;
    color: white;
    border-radius: 5px;
    margin-bottom: 8px;
}

.tool-panel input[type=color] {
    vertical-align: middle;
}

@media(max-width: 600px) {
    body { padding: 12px; }
    header h1 { font-size: 25px; }
}
</style>
</head>

<body>

<header>
    <h1>✦ Canvas Art Studio</h1>
    <p>Create, arrange, edit and download your artwork.</p>
</header>

<div class="gallery" id="gallery"></div>

<script>
const gallery = document.getElementById("gallery");

let selected = null;
let activeArtboard = null;
let drag = null;
let imageCount = 0;

for (let i = 1; i <= 5; i++) {

    const card = document.createElement("section");
    card.className = "card";

    card.innerHTML = `
        <h3>Canvas ${i}</h3>

        <div class="artboard"></div>

        <div class="controls">
            <label class="upload">
                + Upload Images
                <input type="file" accept="image/*" multiple>
            </label>

            <button class="add-text">Add Text</button>
            <button class="delete">Delete Selected</button>
            <button class="download">Download PNG</button>
            <button class="reset">Clear Canvas</button>
        </div>

        <div class="tool-panel">
            <label>Canvas Background</label>
            <input class="background" type="color" value="#ffffff">

            <hr style="border-color:#555;margin:10px 0">

            <label>Selected Layer Size</label>
            <input class="size" type="range"
                min="30" max="350" value="130">

            <label>Rotation</label>
            <input class="rotation" type="range"
                min="0" max="360" value="0">

            <label>Text Content</label>
            <input class="text-content" type="text"
                placeholder="Select a text layer">

            <label>Text Color</label>
            <input class="text-color" type="color"
                value="#000000">

            <label>Text Size</label>
            <input class="font-size" type="range"
                min="10" max="80" value="24">
        </div>
    `;

    gallery.appendChild(card);

    const board = card.querySelector(".artboard");
    const upload = card.querySelector('input[type=file]');

    function selectLayer(layer) {
        if (activeArtboard !== board) {
            selected = null;
        }

        board.querySelectorAll(".selected")
            .forEach(el => el.classList.remove("selected"));

        selected = layer;
        activeArtboard = board;

        if (layer) {
            layer.classList.add("selected");

            const isText = layer.classList.contains("text-layer");

            card.querySelector(".rotation").value =
                Number(layer.dataset.rotation || 0);

            card.querySelector(".size").value =
                Number(layer.dataset.size || 130);

            if (isText) {
                card.querySelector(".text-content").value =
                    layer.textContent;

                card.querySelector(".font-size").value =
                    parseInt(layer.style.fontSize) || 24;

                card.querySelector(".text-color").value =
                    rgbToHex(getComputedStyle(layer).color);
            }
        }
    }

    function rgbToHex(color) {
        const values = color.match(/\d+/g);
        if (!values || values.length < 3) return "#000000";

        return "#" + values.slice(0,3)
            .map(x => Number(x).toString(16).padStart(2,"0"))
            .join("");
    }

    function updateTransform(layer) {
        layer.style.transform =
            `rotate(${layer.dataset.rotation || 0}deg)`;
    }

    function addDrag(layer) {
        layer.addEventListener("pointerdown", e => {
            if (e.button !== 0) return;

            e.preventDefault();
            selectLayer(layer);

            const boardRect = board.getBoundingClientRect();
            const layerRect = layer.getBoundingClientRect();

            drag = {
                layer,
                board,
                card,
                pointerId: e.pointerId,
                offsetX: e.clientX - layerRect.left,
                offsetY: e.clientY - layerRect.top,
                boardRect
            };

            layer.setPointerCapture(e.pointerId);
        });

        layer.addEventListener("pointermove", e => {
            if (!drag || drag.layer !== layer) return;

            const x = e.clientX - drag.boardRect.left -
                drag.offsetX + layer.offsetWidth / 2;

            const y = e.clientY - drag.boardRect.top -
                drag.offsetY + layer.offsetHeight / 2;

            layer.style.left = x + "px";
            layer.style.top = y + "px";
            layer.style.transform += "";
            layer.style.marginLeft = "0";
            layer.style.marginTop = "0";
        });

        layer.addEventListener("pointerup", e => {
            if (drag && drag.layer === layer) drag = null;
        });

        layer.addEventListener("pointercancel", () => {
            drag = null;
        });
    }

    upload.addEventListener("change", e => {
        [...e.target.files].forEach(file => {
            if (!file.type.startsWith("image/")) return;

            const url = URL.createObjectURL(file);
            const img = document.createElement("img");

            img.src = url;
            img.className = "layer";
            img.draggable = false;

            const offset = (imageCount++ % 5) * 15;
            img.style.left = (board.clientWidth / 2 - 65 + offset) + "px";
            img.style.top = (board.clientHeight / 2 - 65 + offset) + "px";

            img.dataset.rotation = 0;
            img.dataset.size = 130;

            board.appendChild(img);
            addDrag(img);
            selectLayer(img);
        });

        upload.value = "";
    });

    card.querySelector(".add-text").onclick = () => {
        const text = document.createElement("div");

        text.className = "text-layer";
        text.textContent = "Your Text";
        text.style.left = "35px";
        text.style.top = "35px";
        text.style.fontSize = "24px";
        text.style.color = "#000000";

        text.dataset.rotation = 0;
        text.dataset.size = 130;

        board.appendChild(text);
        addDrag(text);
        selectLayer(text);
    };

    card.querySelector(".delete").onclick = () => {
        if (!selected || !board.contains(selected)) return;

        if (selected.tagName === "IMG") {
            URL.revokeObjectURL(selected.src);
        }

        selected.remove();
        selected = null;
    };

    card.querySelector(".background").oninput = e => {
        board.style.backgroundColor = e.target.value;
    };

    card.querySelector(".rotation").oninput = e => {
        if (!selected || !board.contains(selected)) return;

        selected.dataset.rotation = e.target.value;
        updateTransform(selected);
    };

    card.querySelector(".size").oninput = e => {
        if (!selected || !board.contains(selected)) return;

        const size = Number(e.target.value);
        selected.dataset.size = size;

        if (selected.tagName === "IMG") {
            selected.style.width = size + "px";
            selected.style.height = size + "px";
        } else {
            selected.style.fontSize = size / 5 + "px";
        }
    };

    card.querySelector(".text-content").oninput = e => {
        if (selected && selected.classList.contains("text-layer")) {
            selected.textContent = e.target.value;
        }
    };

    card.querySelector(".text-color").oninput = e => {
        if (selected && selected.classList.contains("text-layer")) {
            selected.style.color = e.target.value;
        }
    };

    card.querySelector(".font-size").oninput = e => {
        if (selected && selected.classList.contains("text-layer")) {
            selected.style.fontSize = e.target.value + "px";
        }
    };

    board.addEventListener("pointerdown", e => {
        if (e.target === board) {
            selectLayer(null);
        }
    });

    card.querySelector(".reset").onclick = () => {
        board.querySelectorAll("img").forEach(img => {
            URL.revokeObjectURL(img.src);
        });

        board.innerHTML = "";
        board.style.backgroundColor = "#ffffff";

        card.querySelector(".background").value = "#ffffff";
        selected = null;
    };

    card.querySelector(".download").onclick = async () => {
        try {
            const canvas = document.createElement("canvas");
            const rect = board.getBoundingClientRect();

            const scale = 2;
            canvas.width = rect.width * scale;
            canvas.height = rect.height * scale;

            const ctx = canvas.getContext("2d");
            ctx.scale(scale, scale);

            ctx.fillStyle = getComputedStyle(board).backgroundColor;
            ctx.fillRect(0, 0, rect.width, rect.height);

            const layers = [...board.children];

            for (const layer of layers) {
                const x = parseFloat(layer.style.left) || 0;
                const y = parseFloat(layer.style.top) || 0;

                ctx.save();

                if (layer.tagName === "IMG") {
                    const width = layer.offsetWidth;
                    const height = layer.offsetHeight;

                    ctx.translate(x + width / 2, y + height / 2);
                    ctx.rotate((Number(layer.dataset.rotation) || 0) * Math.PI / 180);

                    const img = new Image();
                    img.src = layer.src;

                    await img.decode();

                    ctx.drawImage(
                        img,
                        -width / 2,
                        -height / 2,
                        width,
                        height
                    );
                }

                if (layer.classList.contains("text-layer")) {
                    const style = getComputedStyle(layer);

                    ctx.translate(x, y);
                    ctx.rotate((Number(layer.dataset.rotation) || 0) * Math.PI / 180);
                    ctx.fillStyle = style.color;
                    ctx.font = `${style.fontSize} ${style.fontFamily}`;
                    ctx.textBaseline = "top";

                    const lines = layer.textContent.split("\n");

                    lines.forEach((line, index) => {
                        ctx.fillText(line, 0, index * parseFloat(style.fontSize) * 1.2);
                    });
                }

                ctx.restore();
            }

            const link = document.createElement("a");
            link.download = `canvas-${i}.png`;
            link.href = canvas.toDataURL("image/png");
            link.click();

        } catch (error) {
            alert("Could not export this canvas. Please try again.");
            console.error(error);
        }
    };
}
</script>

</body>
</html>

