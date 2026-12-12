<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Mechanical Keyboard Scroll</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #0d0d0f;
      color: #f5f5f7;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    .scroll-wrapper {
      position: relative;
      height: 500vh;
    }

    .sticky-view {
      position: sticky;
      top: 0;
      width: 100%;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    canvas {
      width: 100%;
      height: 100%;
      display: block;
    }

    .badge {
      position: fixed;
      top: 16px;
      left: 16px;
      z-index: 30;
      background: rgba(15, 15, 18, 0.78);
      backdrop-filter: blur(8px);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 13px;
      border: 1px solid rgba(255, 255, 255, 0.14);
    }

    .caption {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 30;
      background: rgba(15, 15, 18, 0.72);
      padding: 8px 16px;
      border-radius: 10px;
      font-size: 13px;
      color: #d4d4d8;
      border: 1px solid rgba(255, 255, 255, 0.1);
      white-space: nowrap;
    }
  </style>
</head>
<body>
  <div class="badge" id="loaderBadge">Frames: 0 / 180</div>
  <div class="caption" id="stageCaption">Scroll down to explode layers</div>

  <main class="scroll-wrapper" id="scrollWrapper">
    <div class="sticky-view">
      <canvas id="keyboardCanvas"></canvas>
    </div>
  </main>

  <script>
    const TOTAL_FRAMES = 180;
    const canvas = document.getElementById("keyboardCanvas");
    const ctx = canvas.getContext("2d");
    const wrapper = document.getElementById("scrollWrapper");
    const badge = document.getElementById("loaderBadge");
    const caption = document.getElementById("stageCaption");

    // Tumhare folder "frame" ke hisaab se set hai:
    function getFramePath(frameNum) {
      return `frame/Ezgif-frame${frameNum}.png`;
    }

    const frameList = new Array(TOTAL_FRAMES);
    let loadedTotal = 0;
    let smoothFrame = 0;
    let goalFrame = 0;

    function fitCanvas() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      const width = canvas.clientWidth;
      const height = canvas.clientHeight;
      canvas.width = Math.max(1, Math.floor(width * dpr));
      canvas.height = Math.max(1, Math.floor(height * dpr));
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      paintFrame(Math.round(smoothFrame));
    }

    function paintFrame(idx) {
      const safeIdx = Math.max(0, Math.min(TOTAL_FRAMES - 1, idx));
      const img = frameList[safeIdx];
      if (!img || !img.complete || img.naturalWidth === 0) return;

      const viewW = canvas.clientWidth;
      const viewH = canvas.clientHeight;

      ctx.fillStyle = "#0d0d0f";
      ctx.fillRect(0, 0, viewW, viewH);

      const imgRatio = img.naturalWidth / img.naturalHeight;
      const viewRatio = viewW / viewH;

      let drawW, drawH, posX, posY;
      if (viewRatio > imgRatio) {
        drawW = viewW;
        drawH = viewW / imgRatio;
        posX = 0;
        posY = (viewH - drawH) / 2;
      } else {
        drawH = viewH;
        drawW = viewH * imgRatio;
        posX = (viewW - drawW) / 2;
        posY = 0;
      }

      ctx.drawImage(img, posX, posY, drawW, drawH);
    }

    function updateCaption(progress) {
      if (progress < 0.2) {
        caption.textContent = "Assembled Mechanical Keyboard";
      } else if (progress < 0.65) {
        caption.textContent = "Keycaps, Plate & Switches Separating";
      } else {
        caption.textContent = "Full Exploded Architecture View";
      }
    }

    function onScroll() {
      const rect = wrapper.getBoundingClientRect();
      const maxScrollable = wrapper.offsetHeight - window.innerHeight;
      if (maxScrollable <= 0) return;

      const scrolled = Math.min(Math.max(-rect.top, 0), maxScrollable);
      const progress = scrolled / maxScrollable;
      goalFrame = progress * (TOTAL_FRAMES - 1);
      updateCaption(progress);
    }

    function loop() {
      smoothFrame += (goalFrame - smoothFrame) * 0.12;
      paintFrame(Math.round(smoothFrame));
      requestAnimationFrame(loop);
    }

    for (let i = 1; i <= TOTAL_FRAMES; i++) {
      const image = new Image();
      image.src = getFramePath(i);

      image.onload = () => {
        loadedTotal += 1;
        frameList[i - 1] = image;
        badge.textContent = `Frames: ${loadedTotal} / ${TOTAL_FRAMES}`;

        if (i === 1) paintFrame(0);
        if (loadedTotal === TOTAL_FRAMES) {
          badge.textContent = "Ready • Scroll smoothly";
        }
      };

      image.onerror = () => {
        badge.textContent = `Missing: ${image.src}`;
      };
    }

    window.addEventListener("resize", fitCanvas);
    window.addEventListener("scroll", onScroll, { passive: true });

    fitCanvas();
    onScroll();
    requestAnimationFrame(loop);
  </script>
</body>
</html>
