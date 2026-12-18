
const $ = id => document.getElementById(id);

const video = $("video");
const captionLayer = $("captionLayer");

let videoUrl = null;
let captions = [{ id: 1, text: "YOUR CAPTION HERE" }];
let selectedId = 1;
let nextId = 2;
let recognition = null;

function toast(message) {
  const el = $("toast");
  el.textContent = message;
  el.classList.add("show");
  setTimeout(() => el.classList.remove("show"), 2600);
}

function activeCaption() {
  return captions.find(c => c.id === selectedId) || captions[0];
}

function updateCaption() {
  const c = activeCaption();
  captionLayer.textContent = c ? c.text : "";
  $("captionText").value = c ? c.text : "";
  $("textClip").textContent = c ? c.text : "No caption";
  renderCaptionList();
}

function renderCaptionList() {
  const list = $("captionList");
  list.innerHTML = "";

  captions.forEach(c => {
    const row = document.createElement("div");
    row.className = "caption-item" +
      (c.id === selectedId ? " selected" : "");

    const span = document.createElement("span");
    span.textContent = c.text || "(empty caption)";

    const edit = document.createElement("button");
    edit.textContent = "Edit";
    edit.onclick = () => {
      selectedId = c.id;
      updateCaption();
    };

    const del = document.createElement("button");
    del.textContent = "×";
    del.onclick = () => {
      captions = captions.filter(x => x.id !== c.id);

      if (!captions.length) {
        captions = [{ id: nextId++, text: "" }];
      }

      selectedId = captions[0].id;
      updateCaption();
    };

    row.append(span, edit, del);
    list.append(row);
  });
}

function formatTime(t) {
  if (!Number.isFinite(t)) return "00:00";

  const m = Math.floor(t / 60);
  const s = Math.floor(t % 60);

  return String(m).padStart(2, "0") +
    ":" + String(s).padStart(2, "0");
}

function updateTime() {
  $("timeDisplay").textContent =
    `${formatTime(video.currentTime)} / ${formatTime(video.duration)}`;

  if (Number.isFinite(video.duration) && video.duration > 0) {
    $("seek").value =
      video.currentTime / video.duration * 1000;
  }
}

function loadVideo(file) {
  if (!file) return;

  if (!file.type.startsWith("video/")) {
    toast("Please choose a video file.");
    return;
  }

  if (videoUrl) URL.revokeObjectURL(videoUrl);

  videoUrl = URL.createObjectURL(file);
  video.src = videoUrl;
  video.style.display = "block";

  $("emptyState").style.display = "none";

  video.load();
  $("videoClip").textContent = file.name;
  $("timelineDuration").textContent = file.name;

  toast("Video loaded successfully!");
}

$("videoInput").addEventListener("change", e => {
  loadVideo(e.target.files[0]);
});

$("stage").addEventListener("dragover", e => {
  e.preventDefault();
});

$("stage").addEventListener("drop", e => {
  e.preventDefault();
  loadVideo(e.dataTransfer.files[0]);
});

$("playBtn").onclick = () => {
  if (!video.src) {
    toast("Upload a video first.");
    return;
  }

  if (video.paused) video.play();
  else video.pause();
};

video.addEventListener("play", () => {
  $("playBtn").textContent = "Ⅱ";
});

video.addEventListener("pause", () => {
  $("playBtn").textContent = "▶";
});

video.addEventListener("timeupdate", updateTime);

video.addEventListener("loadedmetadata", () => {
  updateTime();
  $("timelineDuration").textContent = formatTime(video.duration);
});

$("seek").oninput = () => {
  if (Number.isFinite(video.duration)) {
    video.currentTime =
      $("seek").value / 1000 * video.duration;
  }
};

$("muteBtn").onclick = () => {
  video.muted = !video.muted;
  $("muteBtn").textContent = video.muted ? "×" : "♫";
};

$("toggleMute").onclick = () => {
  video.muted = !video.muted;
  toast(video.muted ? "Video muted" : "Video unmuted");
};

$("captionText").oninput = () => {
  const c = activeCaption();

  if (c) {
    c.text = $("captionText").value;
    captionLayer.textContent = c.text;
    renderCaptionList();
  }
};

$("addCaption").onclick = () => {
  const c = {
    id: nextId++,
    text: "New caption"
  };

  captions.push(c);
  selectedId = c.id;
  updateCaption();
};

$("clearCaption").onclick = () => {
  const c = activeCaption();

  if (c) {
    c.text = "";
    updateCaption();
  }
};

$("fontSize").oninput = () => {
  $("fontSizeOut").value = $("fontSize").value + "px";
  captionLayer.style.fontSize = $("fontSize").value + "px";
};

$("fontColor").oninput = () => {
  captionLayer.style.color = $("fontColor").value;
};

$("captionPosition").onchange = () => {
  captionLayer.classList.remove("pos-top", "pos-middle");

  if ($("captionPosition").value === "top") {
    captionLayer.classList.add("pos-top");
  }

  if ($("captionPosition").value === "middle") {
    captionLayer.classList.add("pos-middle");
  }
};

function setStyle(style) {
  captionLayer.classList.remove(
    "style-outline",
    "style-neon",
    "style-highlight",
    "style-gradient"
  );

  if (style !== "classic") {
    captionLayer.classList.add("style-" + style);
  }

  $("captionStyle").value = style;
}

$("captionStyle").onchange = () => {
  setStyle($("captionStyle").value);
};

document.querySelectorAll(".preset").forEach(button => {
  button.onclick = () => setStyle(button.dataset.preset);
});

$("volume").oninput = () => {
  video.volume = $("volume").value / 100;
  $("volumeOut").value = $("volume").value + "%";
};

document.querySelectorAll(".tab").forEach(button => {
  button.onclick = () => switchPanel(button.dataset.panel);
});

document.querySelectorAll(".nav[data-tab]").forEach(button => {
  button.onclick = () => switchPanel(button.dataset.tab);
});

function switchPanel(name) {
  document.querySelectorAll(".tab").forEach(button => {
    button.classList.toggle("active", button.dataset.panel === name);
  });

  document.querySelectorAll(".panel").forEach(panel => {
    panel.classList.toggle("active", panel.id === "panel-" + name);
  });
}

$("projectsNav").onclick = () => {
  toast("Projects are stored only in this browser.");
};

// Microphone dictation
const SpeechRecognition =
  window.SpeechRecognition || window.webkitSpeechRecognition;

$("micBtn").onclick = () => {
  if (!SpeechRecognition) {
    $("speechStatus").textContent =
      "Speech recognition is not supported in this browser.";
    return;
  }

  if (recognition) {
    recognition.stop();
    recognition = null;
    $("micBtn").textContent = "🎙 Start microphone dictation";
    return;
  }

  recognition = new SpeechRecognition();
  recognition.lang = "hi-IN";
  recognition.continuous = true;
  recognition.interimResults = true;

  $("micBtn").textContent = "■ Stop dictation";
  $("speechStatus").textContent = "Listening...";

  recognition.onresult = e => {
    let text = "";

    for (let i = e.resultIndex; i < e.results.length; i++) {
      text += e.results[i][0].transcript;
    }

    const c = activeCaption();

    if (c) {
      c.text = text;
      captionLayer.textContent = text;
      $("captionText").value = text;
      renderCaptionList();
    }
  };

  recognition.onerror = e => {
    $("speechStatus").textContent = "Microphone error: " + e.error;
  };

  recognition.onend = () => {
    $("micBtn").textContent = "🎙 Start microphone dictation";
    recognition = null;
    $("speechStatus").textContent = "Dictation stopped.";
  };

  recognition.start();
};

// Video export as WebM
function wrapText(ctx, text, maxWidth) {
  const words = text.split(/\s+/);
  const lines = [];
  let line = "";

  for (const word of words) {
    const test = line ? line + " " + word : word;

    if (ctx.measureText(test).width > maxWidth && line) {
      lines.push(line);
      line = word;
    } else {
      line = test;
    }
  }

  if (line) lines.push(line);
  return lines;
}

function drawExportFrame(ctx) {
  const w = 1080;
  const h = 1920;

  ctx.fillStyle = "#000";
  ctx.fillRect(0, 0, w, h);

  if (video.videoWidth) {
    const scale = Math.min(
      w / video.videoWidth,
      h / video.videoHeight
    );

    const dw = video.videoWidth * scale;
    const dh = video.videoHeight * scale;

    ctx.drawImage(
      video,
      (w - dw) / 2,
      (h - dh) / 2,
      dw,
      dh
    );
  }

  const text = activeCaption()?.text || "";
  if (!text) return;

  const size = Number($("fontSize").value) * 2;

  ctx.font = `800 ${size}px Arial`;
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";

  const lines = wrapText(ctx, text, w * 0.84);
  const lineHeight = size * 1.12;

  let y =
    $("captionPosition").value === "top" ? h * 0.17 :
    $("captionPosition").value === "middle" ? h * 0.5 :
    h * 0.82;

  if (lines.length > 1) {
    y -= (lines.length - 1) * lineHeight / 2;
  }

  lines.forEach(line => {
    const style = $("captionStyle").value;

    if (style === "highlight") {
      const width = ctx.measureText(line).width + 34;
      ctx.fillStyle = "#f6d84a";
      ctx.fillRect(width / 2 * -1 + w / 2, y - lineHeight / 2, width, lineHeight);
      ctx.fillStyle = "#17131e";
    } else {
      ctx.fillStyle = $("fontColor").value;
      ctx.shadowColor = style === "neon" ? "#a45aff" : "#000";
      ctx.shadowBlur = style === "neon" ? 22 : 5;

      if (style === "outline") {
        ctx.lineWidth = 7;
        ctx.strokeStyle = "#080808";
        ctx.strokeText(line, w / 2, y);
      }
    }

    ctx.fillText(line, w / 2, y);
    ctx.shadowBlur = 0;
    y += lineHeight;
  });
}

let exporting = false;

async function exportVideo() {
  if (!video.src || !video.videoWidth) {
    toast("Upload a video before exporting.");
    return;
  }

  if (!window.MediaRecorder ||
      !HTMLCanvasElement.prototype.captureStream) {
    toast("Try desktop Chrome or Edge for video export.");
    return;
  }

  if (exporting) return;
  exporting = true;

  $("exportBtn").textContent = "Preparing...";

  const canvas = document.createElement("canvas");
  canvas.width = 1080;
  canvas.height = 1920;

  const ctx = canvas.getContext("2d");
  const stream = canvas.captureStream(30);

  let sourceStream = null;

  try {
    if (video.captureStream) {
      sourceStream = video.captureStream();
    }
  } catch (e) {}

  if (sourceStream) {
    sourceStream.getAudioTracks().forEach(track => {
      stream.addTrack(track);
    });
  }

  const mime = [
    "video/webm;codecs=vp9,opus",
    "video/webm;codecs=vp8,opus",
    "video/webm"
  ].find(type => MediaRecorder.isTypeSupported(type));

  let recorder;

  try {
    recorder = new MediaRecorder(
      stream,
      mime ? { mimeType: mime } : undefined
    );
  } catch (e) {
    toast("Could not start export.");
    exporting = false;
    $("exportBtn").textContent = "Export video";
    return;
  }

  const chunks = [];

  recorder.ondataavailable = e => {
    if (e.data.size) chunks.push(e.data);
  };

  recorder.onstop = () => {
    const blob = new Blob(chunks, {
      type: recorder.mimeType || "video/webm"
    });

    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");

    link.href = url;
    link.download = "clipforge-export.webm";
    link.click();

    setTimeout(() => URL.revokeObjectURL(url), 30000);

    stream.getTracks().forEach(track => track.stop());

    exporting = false;
    $("exportBtn").textContent = "Export video";
    toast("Export complete!");
  };

  const oldTime = video.currentTime;
  const wasPaused = video.paused;

  video.currentTime = 0;
  video.muted = false;

  await new Promise(resolve => {
    if (video.readyState >= 2) resolve();
    else video.addEventListener("seeked", resolve, { once: true });
  });

  recorder.start();

  let raf;

  function paint() {
    drawExportFrame(ctx);

    if (!video.ended && recorder.state === "recording") {
      raf = requestAnimationFrame(paint);
    }
  }

  paint();

  try {
    await video.play();
  } catch (e) {
    toast("Press play and try export again.");
    recorder.stop();
    return;
  }

  video.onended = () => {
    cancelAnimationFrame(raf);
    drawExportFrame(ctx);

    if (recorder.state === "recording") {
      recorder.stop();
    }

    video.onended = null;

    if (wasPaused) {
      video.pause();
      video.currentTime = oldTime;
    }
  };
}

$("exportBtn").onclick = exportVideo;

updateCaption();
