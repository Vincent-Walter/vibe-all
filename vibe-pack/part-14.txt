/*!
 * ══════════════════════════════════════════════════════════════════════════
 *  给 AI 的接入指令 —— 收到本文件，就按这里把录制功能接进目标页面
 * ══════════════════════════════════════════════════════════════════════════
 *  1. 内联：把本文件全文粘进页面里的一个 script 标签，不要用 src 外链。
 *  2. 挂载：在页面脚本里加一处（canvas / audio / beforeStart 按页面实际代码替换）：
 *       const rec = CanvasRecorder.attach({
 *         canvas: <页面主画布：renderer.domElement 或 '#stage' 对应的元素>,
 *         audio: () => ({ ctx: <页面的 AudioContext>, node: <走 Web Audio 的节点，如 analyser> }),  // 页面没声音就删掉这行
 *         beforeStart: () => { <AudioContext.resume() / 启动播放或合成器> },                            // 页面没声音就删掉这行
 *         filename: '<页面英文名>'
 *       });
 *     省略 canvas 时组件会自动选同屏面积最大的可见 canvas；audio 也可以直接返回一个 AudioNode。
 *  3. 界面：默认用组件自带的 Shadow DOM 界面（右上角「录制」→ 选时长 → 停止后「下载视频」），不用写任何 HTML/CSS。
 *     页面已有导出按钮：加 trigger: <该按钮元素>；想完全自绘界面：传 ui:false，再调 rec.begin(10) / rec.stop()。
 *  4. 声音：组件只录 Web Audio 节点。页面若只有 audio 标签，先用 createMediaElementSource 接到
 *     AnalyserNode 再传给 audio；纯画面页面不传 audio（录出来是无声视频）。
 *  5. 约束：不要改写本文件，不要另写一套 captureStream / MediaRecorder。
 *     接完自检：连续录两次都应有画面 + 音轨，且时长可拖动。
 * ══════════════════════════════════════════════════════════════════════════
 * CanvasRecorder v1.0.1 — 把「Canvas 画面 + Web Audio 声音」录成视频的零依赖单文件组件
 * ---------------------------------------------------------------------------
 * 从《声波之城》的录制功能拆出：保留 captureStream + MediaStreamDestination + MediaRecorder
 * + WebM 时长修补的完整链路，去掉所有业务耦合，并补上原版的两个隐患：
 *   1) 连续录第二次不再丢音轨（每次录制新建独立的 MediaStreamAudioDestinationNode）
 *   2) 不再依赖页面现有的 HTML / CSS（界面在 Shadow DOM 里自建，样式互不影响）
 *
 * ── 最简用法（页面已有 canvas 和 AudioContext）──────────────────────────────
 *   ① 用 <script src="canvas-recorder.js"> 引入本文件；
 *      （单文件 HTML 直接把本文件全部内容粘进页面里的一个 script 标签即可）
 *   ② 在页面脚本里：
 *     const rec = CanvasRecorder.attach({
 *       canvas: document.querySelector('canvas'),          // 或 () => renderer.domElement；省略=自动取最大的可见 canvas
 *       audio: () => ({ ctx: audioCtx, node: analyser }),  // 要录进视频的声音节点（也可直接返回 AudioNode）
 *       beforeStart: () => { audioCtx.resume(); },         // 开始前钩子：初始化 / 自动起播
 *       filename: 'my-scene',                              // 下载文件名前缀，默认 capture
 *     });
 *   → 右上角出现「录制」按钮：点开选 10 秒 / 20 秒 / 手动，停止后出现「下载视频」。
 *
 * ── 纯代码控制（ui:false，自绘界面）───────────────────────────────────────
 *   const rec = CanvasRecorder.attach({ ui: false, canvas, audio, beforeStart,
 *     onDone(blob, info){ ... } });   // info: { url, filename, ext, mime, size, durationMs }
 *   rec.begin(10);   // 10 秒后自动停；0 = 手动（上限 maxSeconds，默认 300 秒）
 *   rec.stop();
 *   rec.destroy();
 *
 * ── 挂到页面已有按钮上（不注入悬浮按钮，其余界面照旧）────────────────────
 *   CanvasRecorder.attach({ trigger: document.getElementById('myBtn'), canvas, audio });
 *
 * ── 选项 ────────────────────────────────────────────────────────────────
 *   canvas               HTMLCanvasElement | () => Element | null   默认自动挑同屏面积最大的可见 canvas
 *   audio                {ctx, node} | AudioNode | () => 上述         tap 点建议放在总音量/静音增益之前（如 analyser）
 *   beforeStart(rec)     开始录制前调用（init AudioContext / 自动起播），可返回 Promise
 *   filename             'capture'       下载名：前缀-YYYYMMDD-HHMMSS.webm / .mp4
 *   fps                  60              canvas.captureStream(fps)
 *   videoBitsPerSecond   7000000
 *   audioBitsPerSecond   192000
 *   mimeCandidates       [...]           依次用 MediaRecorder.isTypeSupported 取第一个可用的
 *   durations            [10, 20, 0]     浮层里的快捷时长（秒），0 = 手动
 *   maxSeconds           300             手动录制上限（秒）；0 = 不限
 *   timeslice            1000            recorder.start(timeslice)
 *   ui                   true | false | { position, label, title, hint, accent, zIndex }
 *                        position: 'top-right' | 'top-left' | 'bottom-right' | 'bottom-left'
 *   trigger              HTMLElement     用页面已有按钮开合浮层
 *   autoDownload         false           生成后自动触发下载
 *   onStart(limit) / onDone(blob, info) / onError(message)
 *
 * ── 控制器与静态方法 ────────────────────────────────────────────────────
 *   rec.begin(seconds) · rec.stop() · rec.destroy()
 *   rec.state（idle | starting | recording | stopping | finishing | destroyed）· rec.blob · rec.filename
 *   CanvasRecorder.supported() · pickMime(list) · fixWebmDuration(blob, ms) · download(blob, name)
 */
(function (root, factory) {
  if (typeof module === 'object' && module.exports) module.exports = factory();
  else root.CanvasRecorder = factory();
})(typeof globalThis !== 'undefined' ? globalThis : this, function () {
  'use strict';

  const VERSION = '1.0.1';
  const MIME_CANDIDATES = [
    'video/webm;codecs=vp9,opus',
    'video/webm;codecs=vp8,opus',
    'video/webm',
    'video/mp4;codecs=avc1.42E01E,mp4a.40.2',
    'video/mp4'
  ];

  const pad2 = n => String(n).padStart(2, '0');
  const fmtTime = sec => pad2(Math.floor(sec / 60)) + ':' + pad2(Math.floor(sec % 60));
  const esc = s => String(s == null ? '' : s)
    .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');

  function stamp() {
    const d = new Date();
    return d.getFullYear() + pad2(d.getMonth() + 1) + pad2(d.getDate()) + '-' +
      pad2(d.getHours()) + pad2(d.getMinutes()) + pad2(d.getSeconds());
  }

  /* ---------- 能力检测 / 编码协商 ---------- */
  function supported() {
    return typeof window !== 'undefined' &&
      typeof window.MediaRecorder !== 'undefined' &&
      typeof HTMLCanvasElement !== 'undefined' &&
      !!HTMLCanvasElement.prototype.captureStream;
  }

  function pickMime(list) {
    if (!supported() || typeof MediaRecorder.isTypeSupported !== 'function') return '';
    const arr = (list && list.length) ? list : MIME_CANDIDATES;
    for (let i = 0; i < arr.length; i++) {
      if (MediaRecorder.isTypeSupported(arr[i])) return arr[i];
    }
    return '';
  }

  /* ---------- WebM 时长修补 ----------
   * Chrome 的 MediaRecorder 产出 WebM 时不写 Segment/Info 里的 Duration，
   * 播放器里表现为「时长未知、不能拖动进度条」。这里直接在 EBML 里补上 / 改写 Duration。
   * 单位与 TimecodeScale 对应（默认 1,000,000ns = 1ms），所以传入毫秒。 */
  async function fixWebmDuration(blob, durationMs) {
    if (!blob || blob.type.indexOf('webm') < 0) return blob;
    if (!isFinite(durationMs) || durationMs <= 0) return blob;
    try {
      const buf = new Uint8Array(await blob.arrayBuffer());
      const view = new DataView(buf.buffer);

      const readId = p => {
        const b = buf[p];
        let len = 1, mask = 0x80;
        while (len <= 4 && !(b & mask)) { mask >>= 1; len++; }
        if (len > 4) return null;
        let v = 0;
        for (let i = 0; i < len; i++) v = v * 256 + buf[p + i];
        return { v, len };
      };
      const readSize = p => {
        const b = buf[p];
        let len = 1, mask = 0x80;
        while (len <= 8 && !(b & mask)) { mask >>= 1; len++; }
        if (len > 8) return null;
        let val = b & (mask - 1);
        let unknown = val === (mask - 1);
        for (let i = 1; i < len; i++) {
          val = val * 256 + buf[p + i];
          if (buf[p + i] !== 0xff) unknown = false;
        }
        return { v: val, len, unknown };
      };

      /* 1. 找 Segment（0x18538067）；长度已知的 Segment 不动 */
      let p = 0, segStart = -1, segKnown = false;
      while (p < buf.length) {
        const id = readId(p); if (!id) return blob;
        const sz = readSize(p + id.len); if (!sz) return blob;
        if (id.v === 0x18538067) { segStart = p + id.len + sz.len; segKnown = !sz.unknown; break; }
        p += id.len + sz.len + sz.v;
      }
      if (segStart < 0 || segKnown) return blob;

      /* 2. 在 Segment 子元素里找 Info（0x1549A966） */
      let q = segStart, infoSizePos = -1, infoSize = null;
      while (q < buf.length) {
        const id = readId(q); if (!id) return blob;
        const sz = readSize(q + id.len); if (!sz) return blob;
        if (id.v === 0x1549A966) { infoSizePos = q + id.len; infoSize = sz; break; }
        if (sz.unknown) return blob;
        q += id.len + sz.len + sz.v;
      }
      if (infoSizePos < 0) return blob;

      const dataStart = infoSizePos + infoSize.len;
      const dataEnd = dataStart + infoSize.v;

      /* 3. Info 里已有 Duration（0x4489）就地改写 */
      let dq = dataStart;
      while (dq < dataEnd) {
        const id = readId(dq); if (!id) break;
        const sz = readSize(dq + id.len); if (!sz) break;
        if (id.v === 0x4489) {
          if (sz.v === 8) view.setFloat64(dq + id.len + sz.len, durationMs, false);
          else if (sz.v === 4) view.setFloat32(dq + id.len + sz.len, durationMs, false);
          return new Blob([buf], { type: blob.type });
        }
        dq += id.len + sz.len + sz.v;
      }

      /* 4. 没有就追加一个 8 字节浮点的 Duration，并把 Info 的长度改写为已知的 8 字节 vint */
      const dur = new Uint8Array(11);
      dur[0] = 0x44; dur[1] = 0x89; dur[2] = 0x88;
      new DataView(dur.buffer).setFloat64(3, durationMs, false);

      const sizeBytes = new Uint8Array(8);
      sizeBytes[0] = 0x01;
      let rest = infoSize.v + dur.length;
      for (let i = 7; i >= 1; i--) { sizeBytes[i] = rest & 0xff; rest = Math.floor(rest / 256); }

      const out = new Uint8Array(buf.length - infoSize.len + 8 + dur.length);
      let o = 0;
      out.set(buf.subarray(0, infoSizePos), o); o += infoSizePos;
      out.set(sizeBytes, o); o += 8;
      out.set(buf.subarray(dataStart, dataEnd), o); o += infoSize.v;
      out.set(dur, o); o += dur.length;
      out.set(buf.subarray(dataEnd), o);
      return new Blob([out], { type: blob.type });
    } catch (err) {
      return blob;
    }
  }

  /* ---------- 触发一次浏览器下载 ---------- */
  function download(blob, filename) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename || 'capture.webm';
    a.style.display = 'none';
    (document.body || document.documentElement).appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 10000);
  }

  /* ---------- 默认界面（Shadow DOM，自带样式，不影响宿主页面） ---------- */
  function createUI(opts, controller) {
    const u = (opts.ui && typeof opts.ui === 'object') ? opts.ui : {};
    const position = u.position || 'top-right';
    const accent = u.accent || '#3fe7d4';
    const label = u.label == null ? '录制' : String(u.label);
    const title = u.title || '导出视频';
    const hint = u.hint || '录制当前画面与声音，界面不会入镜。';
    const durations = Array.isArray(opts.durations) ? opts.durations : [10, 20, 0];

    const host = document.createElement('div');
    host.setAttribute('data-canvas-recorder', '');
    if (u.zIndex != null) host.style.zIndex = String(u.zIndex);
    const root = host.attachShadow({ mode: 'open' });

    root.innerHTML = `
<style>
:host{ all:initial; position:fixed; inset:0; z-index:2147483000; pointer-events:none;
  --accent:${esc(accent)};
  --ink:#e9f4f7;
  font-family:system-ui,-apple-system,"PingFang SC","Microsoft YaHei","Noto Sans SC",sans-serif; }
*,*::before,*::after{ box-sizing:border-box; }
button{ font-family:inherit; }

.fab{ position:absolute; pointer-events:auto; display:inline-flex; align-items:center; gap:7px;
  height:32px; padding:0 13px 0 11px; border-radius:999px; cursor:pointer; user-select:none;
  color:var(--ink); font-size:12px; letter-spacing:.06em; line-height:1;
  background:rgba(10,16,24,.74); border:1px solid rgba(255,255,255,.15);
  -webkit-backdrop-filter:blur(16px) saturate(130%); backdrop-filter:blur(16px) saturate(130%);
  box-shadow:0 8px 26px rgba(0,0,0,.42);
  transition:border-color .18s ease, color .18s ease, transform .18s ease, background .18s ease; }
.fab:hover{ border-color:var(--accent); color:#e6fffb; transform:translateY(-1px); }
.fab:active{ transform:translateY(0); }
.fab svg{ width:14px; height:14px; flex:none; color:var(--accent); }
.fab.pos-top-right{ top:16px; right:16px; }
.fab.pos-top-left{ top:16px; left:16px; }
.fab.pos-bottom-right{ bottom:16px; right:16px; }
.fab.pos-bottom-left{ bottom:16px; left:16px; }

.pop{ position:absolute; left:0; top:0; width:232px; padding:14px 14px 12px; pointer-events:auto;
  background:linear-gradient(180deg, rgba(15,24,35,.96), rgba(7,12,19,.98));
  border:1px solid rgba(255,255,255,.11); border-radius:12px;
  -webkit-backdrop-filter:blur(20px) saturate(130%); backdrop-filter:blur(20px) saturate(130%);
  box-shadow:0 22px 60px rgba(0,0,0,.6);
  opacity:0; visibility:hidden; transform:translateY(6px);
  transition:opacity .2s ease, transform .2s ease, visibility .2s; }
.pop.on{ opacity:1; visibility:visible; transform:none; }
.pop-h{ font-size:11px; letter-spacing:.16em; color:rgba(233,244,247,.74); margin-bottom:11px; }
.pop-row{ display:flex; gap:6px; }
.pop-opt{ flex:1; height:30px; cursor:pointer; border-radius:7px; background:rgba(255,255,255,.05);
  border:1px solid rgba(255,255,255,.10); color:rgba(233,244,247,.84); font-size:11px; transition:.16s ease; }
.pop-opt:hover{ border-color:var(--accent); color:#e6fffb; background:rgba(255,255,255,.09); }
.pop-p{ margin:10px 0 0; font-size:10px; line-height:1.6; color:rgba(233,244,247,.42); }

.bar{ position:absolute; top:22px; left:50%; transform:translateX(-50%) translateY(-8px);
  display:flex; align-items:center; gap:11px; padding:7px 8px 7px 14px; border-radius:999px;
  pointer-events:auto; white-space:nowrap;
  background:rgba(12,8,10,.88); border:1px solid rgba(255,90,90,.4);
  -webkit-backdrop-filter:blur(18px); backdrop-filter:blur(18px); box-shadow:0 12px 34px rgba(0,0,0,.55);
  opacity:0; visibility:hidden; transition:.22s ease; }
.bar.on{ opacity:1; visibility:visible; transform:translateX(-50%); }
.bar-dot{ width:7px; height:7px; border-radius:50%; background:#ff5a5a; box-shadow:0 0 12px #ff5a5a;
  animation:cr-pulse 1.1s infinite; }
@keyframes cr-pulse{ 50%{ opacity:.25; transform:scale(.85); } }
.bar-time{ font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace; font-size:11px;
  letter-spacing:.12em; color:#ffd9d9; min-width:36px; }
.bar-stop{ height:26px; padding:0 12px; border-radius:999px; cursor:pointer; background:rgba(255,90,90,.16);
  border:1px solid rgba(255,90,90,.45); color:#ffd9d9; font-size:11px; letter-spacing:.06em; }
.bar-stop:hover{ background:rgba(255,90,90,.3); }

.res{ position:absolute; left:50%; bottom:32px; transform:translateX(-50%) translateY(8px);
  display:flex; align-items:center; gap:14px; padding:11px 12px 11px 16px; border-radius:10px;
  pointer-events:auto; white-space:nowrap;
  background:rgba(10,16,24,.94); border:1px solid rgba(63,231,212,.32);
  -webkit-backdrop-filter:blur(18px); backdrop-filter:blur(18px); box-shadow:0 18px 45px rgba(0,0,0,.55);
  opacity:0; visibility:hidden; transition:.22s ease; }
.res.on{ opacity:1; visibility:visible; transform:translateX(-50%); }
.res-info{ font-size:11px; color:rgba(233,244,247,.74); letter-spacing:.04em; }
.res-dl{ height:28px; padding:0 14px; border-radius:7px; display:inline-flex; align-items:center;
  font-size:11px; color:#04120f; font-weight:600; text-decoration:none; cursor:pointer;
  background:linear-gradient(120deg,#6ff3e2,#3fe7d4 55%,#4fd0ff); }
.res-close{ height:28px; padding:0 10px; border-radius:7px; cursor:pointer; font-size:11px;
  background:transparent; border:1px solid rgba(255,255,255,.14); color:rgba(233,244,247,.62); }
.res-close:hover{ border-color:rgba(255,255,255,.3); color:#e9f4f7; }

.toast{ position:absolute; left:50%; top:72px; transform:translateX(-50%) translateY(-6px);
  padding:9px 16px; border-radius:8px; font-size:12px; color:#e9f4f7; white-space:nowrap;
  background:rgba(12,20,30,.95); border:1px solid rgba(255,255,255,.13);
  box-shadow:0 14px 40px rgba(0,0,0,.5);
  opacity:0; visibility:hidden; transition:.2s ease; pointer-events:none; }
.toast.on{ opacity:1; visibility:visible; transform:translateX(-50%); }
</style>
${opts.trigger ? '' : `<button class="fab pos-${esc(position)}" type="button" aria-label="${esc(title)}" title="${esc(title)}">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2.5" y="6" width="13" height="12" rx="2.5"/><path d="M15.5 10.5l5-3v9l-5-3"/></svg>
  ${label ? `<span>${esc(label)}</span>` : ''}
</button>`}
<div class="pop" role="dialog" aria-label="${esc(title)}">
  <div class="pop-h">${esc(title)}</div>
  <div class="pop-row"></div>
  <p class="pop-p">${esc(hint)}</p>
</div>
<div class="bar"><i class="bar-dot"></i><span class="bar-time">00:00</span><button class="bar-stop" type="button">停止并保存</button></div>
<div class="res"><span class="res-info">视频已生成</span><a class="res-dl" download>下载视频</a><button class="res-close" type="button">关闭</button></div>
<div class="toast"></div>`;

    const $ = s => root.querySelector(s);
    const fab = $('.fab'), pop = $('.pop'), popRow = $('.pop-row');
    const bar = $('.bar'), timeEl = $('.bar-time');
    const res = $('.res'), infoEl = $('.res-info'), dlEl = $('.res-dl');
    const toastEl = $('.toast');

    durations.forEach(sec => {
      const b = document.createElement('button');
      b.type = 'button';
      b.className = 'pop-opt';
      b.dataset.sec = String(sec);
      b.textContent = sec > 0 ? sec + ' 秒' : '手动';
      b.addEventListener('click', () => { hidePop(); controller.begin(sec); });
      popRow.appendChild(b);
    });

    /* 浮层定位：贴着按钮（或 trigger）弹出；下方放不下就翻到上方 */
    function placePop() {
      const anchor = (opts.trigger && opts.trigger.getBoundingClientRect) ? opts.trigger : fab;
      if (!anchor || !anchor.getBoundingClientRect) return;
      const r = anchor.getBoundingClientRect();
      const w = pop.offsetWidth || 232;
      const h = pop.offsetHeight || 120;
      const vw = window.innerWidth, vh = window.innerHeight;
      const left = Math.min(vw - w - 12, Math.max(12, r.left + r.width / 2 - w / 2));
      let top;
      if (r.bottom + 10 + h <= vh - 8) top = r.bottom + 10;
      else if (r.top - 10 - h >= 8) top = r.top - 10 - h;
      else top = Math.max(8, vh - h - 12);
      pop.style.left = Math.round(left) + 'px';
      pop.style.top = Math.round(top) + 'px';
    }
    function showPop() { placePop(); pop.classList.add('on'); }
    function hidePop() { pop.classList.remove('on'); }
    function togglePop() {
      if (pop.classList.contains('on')) hidePop();
      else { hideRes(); showPop(); }
    }

    let onTrigger = null;
    if (opts.trigger) {
      onTrigger = e => {
        if (e && e.stopPropagation) e.stopPropagation();
        if (controller.state !== 'idle') return;
        togglePop();
      };
      opts.trigger.addEventListener('click', onTrigger);
    } else if (fab) {
      fab.addEventListener('click', e => {
        e.stopPropagation();
        if (controller.state !== 'idle') return;
        togglePop();
      });
    }

    function onDocClick(e) {
      if (!pop.classList.contains('on')) return;
      const path = (e.composedPath && e.composedPath()) || [];
      if (path.indexOf(pop) > -1 || path.indexOf(host) > -1) return;
      if (opts.trigger && opts.trigger.contains && opts.trigger.contains(e.target)) return;
      hidePop();
    }
    function onKey(e) { if (e.key === 'Escape') hidePop(); }
    function onResize() { if (pop.classList.contains('on')) placePop(); }
    document.addEventListener('click', onDocClick, true);
    document.addEventListener('keydown', onKey);
    window.addEventListener('resize', onResize);

    dlEl.addEventListener('click', e => e.stopPropagation());
    $('.res-close').addEventListener('click', e => { e.stopPropagation(); hideRes(); });
    $('.bar-stop').addEventListener('click', e => { e.stopPropagation(); controller.stop(); });

    let toastTimer = 0;
    function toast(msg) {
      toastEl.textContent = msg;
      toastEl.classList.add('on');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove('on'), 2400);
    }
    function showBar() { timeEl.textContent = '00:00'; bar.classList.add('on'); }
    function hideBar() { bar.classList.remove('on'); }
    function setTime(sec) { timeEl.textContent = fmtTime(Math.max(0, sec)); }
    function hideRes() { res.classList.remove('on'); }
    function showResult(size, url, name) {
      infoEl.textContent = '视频已生成 · ' + (size / 1048576).toFixed(1) + ' MB';
      dlEl.href = url;
      dlEl.download = name;
      res.classList.add('on');
    }
    function destroy() {
      clearTimeout(toastTimer);
      document.removeEventListener('click', onDocClick, true);
      document.removeEventListener('keydown', onKey);
      window.removeEventListener('resize', onResize);
      if (opts.trigger && onTrigger) opts.trigger.removeEventListener('click', onTrigger);
      hidePop();
      host.remove();
    }

    (document.body || document.documentElement).appendChild(host);
    return { hidePop, showPop, togglePop, showBar, hideBar, setTime, hideRes, showResult, toast, destroy, host };
  }

  /* ---------- 核心控制器 ---------- */
  function attach(options) {
    const opts = Object.assign({
      canvas: null, audio: null, beforeStart: null, filename: 'capture',
      fps: 60, videoBitsPerSecond: 7000000, audioBitsPerSecond: 192000,
      mimeCandidates: MIME_CANDIDATES, timeslice: 1000, maxSeconds: 300,
      durations: [10, 20, 0], ui: true, trigger: null, autoDownload: false,
      onStart: null, onDone: null, onError: null
    }, options || {});

    let state = 'idle';          // idle | starting | recording | stopping | finishing | destroyed
    let dead = false;
    let recorder = null, stream = null, chunks = [];
    let tapNode = null, dest = null;
    let stopTimer = 0, tickTimer = 0;
    let t0 = 0, durationMs = 0;
    let mime = '', ext = 'webm';
    let url = '', lastBlob = null, lastName = '';
    let ui = null;

    const resolveOpt = v => (typeof v === 'function' ? v() : v);

    /* canvas：显式传入（元素或函数）优先；没传就自动挑同屏面积最大的可见 canvas */
    function pickCanvas() {
      if (opts.canvas != null) {
        let cv = null;
        try { cv = resolveOpt(opts.canvas); } catch (e) { cv = null; }
        return (cv && typeof cv.captureStream === 'function') ? cv : null;
      }
      let best = null, bestArea = 0;
      const list = document.querySelectorAll('canvas');
      for (let i = 0; i < list.length; i++) {
        const c = list[i];
        if (typeof c.captureStream !== 'function') continue;
        const r = c.getBoundingClientRect();
        if (r.width < 2 || r.height < 2) continue;
        const cs = window.getComputedStyle ? getComputedStyle(c) : null;
        if (cs && (cs.display === 'none' || cs.visibility === 'hidden')) continue;
        const area = r.width * r.height;
        if (area > bestArea) { best = c; bestArea = area; }
      }
      return best;
    }

    /* audio：支持 {ctx, node}、直接一个 AudioNode、或返回它们的函数；解析不到就只录画面 */
    function resolveAudio() {
      let a = null;
      try { a = resolveOpt(opts.audio); } catch (e) { return null; }
      if (!a) return null;
      let ctx = null, node = null;
      if (typeof a.connect === 'function' && a.context) { ctx = a.context; node = a; }
      else if (a.ctx && a.node) { ctx = a.ctx; node = a.node; }
      else if (a.context && a.node) { ctx = a.context; node = a.node; }
      if (!ctx || !node) return null;
      if (typeof ctx.createMediaStreamDestination !== 'function' || typeof node.connect !== 'function') return null;
      return { ctx, node };
    }

    function releaseTracks() {
      if (tapNode && dest) { try { tapNode.disconnect(dest); } catch (e) {} }
      tapNode = null; dest = null;
      if (stream) {
        try { stream.getTracks().forEach(t => { try { t.stop(); } catch (e) {} }); } catch (e) {}
      }
      stream = null;
    }

    function fail(msg) {
      if (ui) ui.toast(msg);
      try {
        if (typeof opts.onError === 'function') opts.onError(msg);
        else if (typeof console !== 'undefined') console.warn('[CanvasRecorder] ' + msg);
      } catch (e) {}
    }

    function begin(seconds) {
      if (state !== 'idle') return false;
      if (!supported()) { fail('当前浏览器不支持录制，请用 Chrome / Edge 打开'); return false; }
      if (ui) { ui.hideRes(); ui.hidePop(); }
      state = 'starting';
      let pre = null;
      try {
        if (typeof opts.beforeStart === 'function') pre = opts.beforeStart(controller);
      } catch (e) {
        state = 'idle'; fail('录制初始化失败'); return false;
      }
      if (pre && typeof pre.then === 'function') {
        pre.then(() => start(seconds), () => { state = 'idle'; fail('录制初始化失败'); });
      } else {
        start(seconds);
      }
      return true;
    }

    function start(seconds) {
      if (state !== 'starting' || dead) return;

      const cv = pickCanvas();
      if (!cv) { state = 'idle'; fail('未找到可录制的画布'); return; }
      try { stream = cv.captureStream(opts.fps || 60); }
      catch (e) { state = 'idle'; fail('无法捕获画布'); return; }

      /* 音频：每次录制新建一个 MediaStreamAudioDestinationNode。
       * 原版复用一个 dest，收尾时 stop() 把它的音轨也永久结束了 —— 第二次录制就没有声音。
       * 这里每次独立建、独立停，既能连续录，也不会残留连接。 */
      const a = resolveAudio();
      if (a) {
        try {
          if (a.ctx.state === 'suspended' && typeof a.ctx.resume === 'function') a.ctx.resume();
          dest = a.ctx.createMediaStreamDestination();
          tapNode = a.node;
          a.node.connect(dest);
          const at = dest.stream.getAudioTracks()[0];
          if (at) stream.addTrack(at);
        } catch (e) {
          if (tapNode && dest) { try { tapNode.disconnect(dest); } catch (e2) {} }
          tapNode = null; dest = null;   // 音频挂接失败 → 退化为纯画面录制
        }
      }

      mime = pickMime(opts.mimeCandidates);
      const recOpts = {
        videoBitsPerSecond: opts.videoBitsPerSecond || 7000000,
        audioBitsPerSecond: opts.audioBitsPerSecond || 192000
      };
      if (mime) recOpts.mimeType = mime;
      let rec = null;
      try { rec = new MediaRecorder(stream, recOpts); }
      catch (e1) {
        try { rec = new MediaRecorder(stream); }
        catch (e2) { releaseTracks(); state = 'idle'; fail('录制初始化失败'); return; }
      }
      recorder = rec;
      mime = rec.mimeType || mime || 'video/webm';
      ext = mime.indexOf('mp4') > -1 ? 'mp4' : 'webm';
      chunks = [];
      rec.ondataavailable = e => { if (e.data && e.data.size) chunks.push(e.data); };
      rec.onstop = () => { finish(); };
      rec.onerror = () => { finish(); };
      try { rec.start(opts.timeslice || 1000); }
      catch (e) { recorder = null; releaseTracks(); state = 'idle'; fail('录制初始化失败'); return; }

      t0 = performance.now();
      durationMs = 0;
      state = 'recording';
      if (ui) ui.showBar();
      tickTimer = setInterval(() => { if (ui) ui.setTime((performance.now() - t0) / 1000); }, 200);

      const limit = (typeof seconds === 'number' && seconds > 0)
        ? seconds
        : (opts.maxSeconds > 0 ? opts.maxSeconds : 0);
      if (limit > 0) stopTimer = setTimeout(stop, limit * 1000);
      try { if (typeof opts.onStart === 'function') opts.onStart(limit || 0); } catch (e) {}
    }

    function stop() {
      clearTimeout(stopTimer); stopTimer = 0;
      if (state !== 'recording' || !recorder) return;
      if (recorder.state === 'inactive') return;
      durationMs = performance.now() - t0;   // 以「按下停止」的时刻为准，别把收尾耗时算进去
      state = 'stopping';
      try { recorder.stop(); } catch (e) { finish(); }
    }

    async function finish() {
      if (state !== 'recording' && state !== 'stopping') return;
      state = 'finishing';
      clearInterval(tickTimer); tickTimer = 0;
      clearTimeout(stopTimer); stopTimer = 0;
      if (ui) ui.hideBar();

      const elapsed = durationMs > 0 ? durationMs : (performance.now() - t0);
      durationMs = Math.max(100, Math.round(elapsed));
      const type = mime || 'video/webm';
      const parts = chunks; chunks = [];
      recorder = null;
      releaseTracks();

      let blob = new Blob(parts, { type });
      if (type.indexOf('webm') > -1) {
        try { blob = await fixWebmDuration(blob, durationMs); } catch (e) {}
      }
      if (dead) return;
      if (!blob || !blob.size) { state = 'idle'; fail('录制失败，请重试'); return; }

      if (url) { URL.revokeObjectURL(url); url = ''; }
      url = URL.createObjectURL(blob);
      lastBlob = blob;
      lastName = (opts.filename || 'capture') + '-' + stamp() + '.' + ext;
      state = 'idle';

      if (ui) ui.showResult(blob.size, url, lastName);
      if (opts.autoDownload) download(blob, lastName);
      if (typeof opts.onDone === 'function') {
        try {
          opts.onDone(blob, { url, filename: lastName, ext, mime: type, size: blob.size, durationMs });
        } catch (e) { console.error(e); }
      }
    }

    function destroy() {
      if (dead) return;
      dead = true;
      clearTimeout(stopTimer); stopTimer = 0;
      clearInterval(tickTimer); tickTimer = 0;
      if (recorder) {
        try {
          recorder.onstop = null; recorder.ondataavailable = null; recorder.onerror = null;
          if (recorder.state !== 'inactive') recorder.stop();
        } catch (e) {}
        recorder = null;
      }
      chunks = [];
      releaseTracks();
      if (url) { URL.revokeObjectURL(url); url = ''; }
      if (ui) { ui.destroy(); ui = null; }
      state = 'destroyed';
    }

    const controller = {
      begin, stop, destroy,
      get state() { return state; },
      get isRecording() { return state === 'recording'; },
      get blob() { return lastBlob; },
      get filename() { return lastName; },
      options: opts
    };

    if (opts.ui !== false) ui = createUI(opts, controller);
    return controller;
  }

  return {
    version: VERSION,
    attach,
    supported,
    pickMime,
    fixWebmDuration,
    download
  };
});
//（注：内容由AI生成）