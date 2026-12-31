<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PDF Text Editor</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
<script src="https://unpkg.com/@pdf-lib/fontkit@1.1.1/dist/fontkit.umd.min.js"></script>

<style>
* { box-sizing: border-box; }
body {
    font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", Arial, sans-serif;
    background: #f4f6f9;
    margin: 0;
    padding: 25px;
    color: #333;
}
.container {
    max-width: 1000px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 3px 15px rgba(0,0,0,0.08);
}
h1 { font-size: 25px; margin-top: 0; }
.input-row {
    margin: 15px 0;
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
}
input[type="text"] {
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    width: 220px;
}
button {
    padding: 10px 18px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}
button:hover { background: #0056b3; }
button:disabled { background: #999; cursor: not-allowed; }
#pdf-container {
    margin-top: 20px;
    overflow: auto;
    text-align: center;
    background: #eee;
    padding: 15px;
    min-height: 200px;
}
canvas {
    max-width: 100%;
    height: auto;
    border: 1px solid #ccc;
    background: white;
}
#status {
    margin-top: 12px;
    color: #333;
    font-size: 14px;
    overflow-wrap: anywhere;
    white-space: pre-wrap;
}
.page-controls {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-top: 15px;
}
</style>
</head>
<body>

<div class="container">
    <h1>Editable PDF Editor</h1>
    <p>PDFを読み込み、検索・置換して保存します。保存後は書き出したPDFをプレビューに反映します。</p>

    <div class="input-row">
        <label><strong>PDF：</strong><input type="file" id="upload-pdf" accept=".pdf,application/pdf"></label>
        <label><strong>フォント(.ttf/.otf)：</strong><input type="file" id="upload-font" accept=".ttf,.otf"></label>
    </div>

    <div class="input-row">
        <input type="text" id="search-text" placeholder="検索する文字">
        <input type="text" id="replace-text" placeholder="置換後の文字">
        <button id="replace-button" disabled>Replace All</button>
        <button id="save-button" disabled>Save PDF</button>
    </div>

    <div class="page-controls">
        <button id="prev-page" disabled>前のページ</button>
        <span id="page-info">ページ：0 / 0</span>
        <button id="next-page" disabled>次のページ</button>
    </div>

    <div id="pdf-container">
        <p id="placeholder">ここにPDFのプレビューが表示されます。</p>
        <canvas id="pdf-canvas" style="display:none"></canvas>
    </div>

    <div id="status">PDFをアップロードしてください。</div>
</div>

<script>
if (!window.pdfjsLib || !window.PDFLib) {
    alert("PDFライブラリの読み込みに失敗しました。");
}

pdfjsLib.GlobalWorkerOptions.workerSrc =
    "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js";

const fileInput = document.getElementById("upload-pdf");
const fontInput = document.getElementById("upload-font");
const searchInput = document.getElementById("search-text");
const replaceInput = document.getElementById("replace-text");
const replaceButton = document.getElementById("replace-button");
const saveButton = document.getElementById("save-button");
const canvas = document.getElementById("pdf-canvas");
const ctx = canvas.getContext("2d");
const statusEl = document.getElementById("status");
const pageInfo = document.getElementById("page-info");
const placeholder = document.getElementById("placeholder");
const prevButton = document.getElementById("prev-page");
const nextButton = document.getElementById("next-page");

let pdfDoc = null;
let originalBytes = null;
let customFontBytes = null;
let cachedJaFontBytes = null;
let currentPage = 1;
let totalPages = 0;
const scale = 1.3;
let pageData = [];
let replacementCount = 0;
let isSavedPreview = false;

function showStatus(msg) { statusEl.textContent = msg; }
function containsNonAscii(str) { return /[^\x00-\x7F]/.test(str); }
function sanitizeText(str) { return str.replace(/[\r\n\t]+/g, " "); }

function updateButtons() {
    replaceButton.disabled = !pdfDoc;
    saveButton.disabled = !pdfDoc || pageData.length === 0;
    prevButton.disabled = !pdfDoc || currentPage <= 1;
    nextButton.disabled = !pdfDoc || currentPage >= totalPages;
}

fontInput.addEventListener("change", async (e) => {
    const file = e.target.files[0];
    customFontBytes = file ? await file.arrayBuffer() : null;
    if (file) showStatus(`フォントを読み込みました: ${file.name}`);
});

fileInput.addEventListener("change", async (e) => {
    const file = e.target.files[0];
    if (!file) return;
    try {
        showStatus("PDFを読み込んでいます...");
        originalBytes = await file.arrayBuffer();
        pdfDoc = await pdfjsLib.getDocument({ data: new Uint8Array(originalBytes.slice(0)) }).promise;
        totalPages = pdfDoc.numPages;
        currentPage = 1;
        pageData = [];
        replacementCount = 0;
        isSavedPreview = false;
        placeholder.style.display = "none";
        canvas.style.display = "block";
        await renderPage(currentPage);
        updateButtons();
        showStatus("PDFの読み込みが完了しました。");
    } catch (err) {
        console.error(err);
        showStatus("PDF読み込みエラー: " + err.message);
    }
});

async function renderPage(pageNumber) {
    const page = await pdfDoc.getPage(pageNumber);
    const viewport = page.getViewport({ scale });
    canvas.width = Math.ceil(viewport.width);
    canvas.height = Math.ceil(viewport.height);
    await page.render({ canvasContext: ctx, viewport }).promise;

    // 保存済みPDFを表示中のときは、すでにPDF本体に描画済みなので二重オーバーレイしない
    if (!isSavedPreview) {
        for (const item of pageData.filter(d => d.page === pageNumber)) {
            const [vx, vy] = viewport.convertToViewportPoint(item.x, item.y);
            const w = Math.max(item.width * scale, 4);
            const h = Math.max(item.height * scale, 10);
            ctx.fillStyle = "#ffffff";
            ctx.fillRect(vx - 1, vy - h * 0.9, w + 2, h * 1.2);
            if (item.replace !== "") {
                ctx.fillStyle = "#000000";
                ctx.font = `${item.fontSize * scale}px sans-serif`;
                ctx.textBaseline = "alphabetic";
                ctx.fillText(sanitizeText(item.replace), vx, vy);
            }
        }
    }
    pageInfo.textContent = `ページ：${pageNumber} / ${totalPages}`;
    currentPage = pageNumber;
    updateButtons();
}

prevButton.addEventListener("click", () => currentPage > 1 && renderPage(currentPage - 1));
nextButton.addEventListener("click", () => currentPage < totalPages && renderPage(currentPage + 1));

function measureTextWidth(fullText, item, length, start = 0) {
    const fontSize = Math.abs(item.transform[3]) || Math.abs(item.transform[0]) || 12;
    const c = document.createElement("canvas").getContext("2d");
    c.font = `${fontSize}px sans-serif`;
    const fullW = c.measureText(fullText).width;
    const selW = c.measureText(fullText.substring(start, start + length)).width;
    return fullW ? (item.width || fullW) * selW / fullW : selW;
}

replaceButton.addEventListener("click", async () => {
    const searchValue = searchInput.value;
    const replaceValue = replaceInput.value;
    if (!pdfDoc || !searchValue) return showStatus("検索する文字を入力してください。");

    // 元のPDFから再検索できるように復元
    if (isSavedPreview && originalBytes) {
        pdfDoc = await pdfjsLib.getDocument({ data: new Uint8Array(originalBytes.slice(0)) }).promise;
        isSavedPreview = false;
    }

    pageData = [];
    replacementCount = 0;

    for (let p = 1; p <= totalPages; p++) {
        const page = await pdfDoc.getPage(p);
        const content = await page.getTextContent();
        for (const item of content.items) {
            if (!item.str) continue;
            let idx = 0;
            while ((idx = item.str.indexOf(searchValue, idx)) !== -1) {
                const beforeW = idx === 0 ? 0 : measureTextWidth(item.str, item, idx, 0);
                const matchW = measureTextWidth(item.str, item, searchValue.length, idx);
                const fontSize = Math.abs(item.transform[3]) || Math.abs(item.transform[0]) || 12;
                pageData.push({
                    page: p,
                    x: item.transform[4] + beforeW,
                    y: item.transform[5],
                    width: matchW,
                    height: fontSize,
                    fontSize,
                    replace: replaceValue
                });
                replacementCount++;
                idx += searchValue.length;
            }
        }
    }

    await renderPage(currentPage);
    showStatus(replacementCount ? `${replacementCount}件見つかりました。「Save PDF」を押してください。` : "該当する文字が見つかりませんでした。");
});

async function loadJapaneseFontBytes() {
    if (customFontBytes) return customFontBytes;
    if (cachedJaFontBytes) return cachedJaFontBytes;

    const urls = [
        "https://cdn.jsdelivr.net/gh/googlefonts/noto-cjk@main/Sans/OTF/Japanese/NotoSansCJKjp-Regular.otf",
        "https://fonts.gstatic.com/s/notosansjp/v53/-F6jfjtqLzI2JPCgQBnw7HFyzSD-AsregP8VFBEj75s.ttf"
    ];
    for (const url of urls) {
        try {
            const res = await fetch(url);
            if (res.ok) {
                cachedJaFontBytes = await res.arrayBuffer();
                return cachedJaFontBytes;
            }
        } catch (_) {}
    }
    throw new Error("日本語フォントを取得できませんでした。画面の「フォント(.ttf/.otf)」からローカルのフォントを選択してください。");
}

saveButton.addEventListener("click", async () => {
    if (!originalBytes || pageData.length === 0) return;

    try {
        saveButton.disabled = true;
        showStatus("PDFを保存処理中...");

        const pdfLibDoc = await PDFLib.PDFDocument.load(new Uint8Array(originalBytes.slice(0)));
        const { rgb, StandardFonts, degrees } = PDFLib;

        const hasNonAscii = pageData.some(d => containsNonAscii(d.replace)) || Boolean(customFontBytes);
        let font;
        if (hasNonAscii) {
            if (!window.fontkit) throw new Error("fontkitが読み込まれていません。");
            pdfLibDoc.registerFontkit(window.fontkit);
            const bytes = await loadJapaneseFontBytes();
            font = await pdfLibDoc.embedFont(bytes, { subset: false });
        } else {
            font = await pdfLibDoc.embedFont(StandardFonts.Helvetica);
        }

        const grouped = new Map();
        for (const d of pageData) {
            if (!grouped.has(d.page)) grouped.set(d.page, []);
            grouped.get(d.page).push(d);
        }

        let drawnCount = 0;
        for (const [pageNum, items] of grouped) {
            const page = pdfLibDoc.getPage(pageNum - 1);
            const rot = page.getRotation().angle % 360;

            for (const item of items) {
                const text = sanitizeText(item.replace);
                const fontSize = Math.max(item.fontSize, 6);
                const measuredW = text ? font.widthOfTextAtSize(text, fontSize) : 0;
                const w = Math.max(item.width, measuredW, fontSize * 0.6);
                const h = Math.max(item.height, 10);

                // 1. 元の文字を白塗り
                page.drawRectangle({
                    x: item.x - 1,
                    y: item.y - h * 0.25,
                    width: w + 2,
                    height: h * 1.25,
                    color: rgb(1, 1, 1),
                    rotate: degrees(rot)
                });

                // 2. 白塗りの上に置換後の文字を描画
                if (text !== "") {
                    page.drawText(text, {
                        x: item.x,
                        y: item.y,
                        size: fontSize,
                        font,
                        color: rgb(0, 0, 0),
                        rotate: degrees(rot)
                    });
                }
                drawnCount++;
            }
        }

        const editedBytes = await pdfLibDoc.save({ useObjectStreams: false });

        // ダウンロード
        const blob = new Blob([editedBytes], { type: "application/pdf" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = "edited.pdf";
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 5000);

        // 保存したPDF本体を再読み込みしてプレビューに反映
        pdfDoc = await pdfjsLib.getDocument({ data: new Uint8Array(editedBytes.slice(0)) }).promise;
        totalPages = pdfDoc.numPages;
        isSavedPreview = true;
        await renderPage(currentPage);

        showStatus(`保存完了（${drawnCount}件反映）。保存後のPDFをプレビューに表示しました。`);
    } catch (err) {
        console.error(err);
        showStatus("保存に失敗しました（白塗りのまま中断された可能性があります）:\n" + err.message);
    } finally {
        saveButton.disabled = false;
        updateButtons();
    }
});
</script>
</body>
</html>
