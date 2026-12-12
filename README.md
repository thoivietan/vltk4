// ==UserScript==
// @name         VL4 Auto Helper v3.7
// @namespace    http://tampermonkey.net/
// @version      3.7
// @description  Auto Map, Kênh, Quét bán kính quanh tâm (đủ tầm chiêu), Dã Tẩu (+đổi đồ xanh), Daily (quay full), Hoa Đăng (hook + DOM fallback), Boss/TK + Bộ 2 & Danh hiệu
// @match        *://hoainiem2003.net/*
// @match        *://*.hoainiem2003.net/*
// @grant        none
// ==/UserScript==
/* global S, R, W, H, VL, SK, FAC, vlTkS, vlDuS, invMax */
/* eslint-disable no-multi-spaces */

(function () {
    'use strict';

    const CFG_KEY = 'vl4_auto_helper_v3_cfg';
    const POS_KEY = 'vl4_auto_helper_v3_pos';
    const QZ_LEARN_KEY = 'vl4_qz_learned_bank';
    const DQ_TARGETS = [1000, 5, 60, 1, 4];
    const U_ = 32;

    const defaultCfg = {
        farm: false,
        ch: true,
        patrol: false,
        skipBoss: false,
        radiusOn: false,
        radiusVal: 12,       // Bán kính quét quái quanh tâm (tính bằng ô tọa độ)
        waypoints: {},
        datau: false,
        datauEvBlue: true,
        daily: true,
        spinPaid: true,
        hoadang: false,
        bosstg: false,
        bossbang: false,
        bossSet2: false,
        tongkim: false,
        tkSet2: false,
        tkAutoKite: true,
        min: false
    };

    let cfg = Object.assign({}, defaultCfg, (() => {
        try { return JSON.parse(localStorage.getItem(CFG_KEY) || '{}'); } catch { return {}; }
    })());
    if (!cfg.waypoints || typeof cfg.waypoints !== 'object') cfg.waypoints = {};

    let learnedQz = (() => {
        try { return JSON.parse(localStorage.getItem(QZ_LEARN_KEY) || '{}'); } catch { return {}; }
    })();

    let cachedAchList = [];

    const saveCfg = () => { try { localStorage.setItem(CFG_KEY, JSON.stringify(cfg)); } catch {} };
    const saveQzBank = () => { try { localStorage.setItem(QZ_LEARN_KEY, JSON.stringify(learnedQz)); } catch {} };
    const sleep = (ms) => new Promise(r => setTimeout(r, ms));
    const norm = s => String(s || '').toLowerCase().normalize('NFC').replace(/\s+/g, ' ').trim();

    const getS  = () => (typeof S  !== 'undefined' ? S  : window.S);
    const getR  = () => (typeof R  !== 'undefined' ? R  : (window.R || window.R_ALIAS));
    const getW  = () => (typeof W  !== 'undefined' ? W  : window.W);
    const getH  = () => (typeof H  !== 'undefined' ? H  : window.H);
    const getVL = () => (typeof VL !== 'undefined' ? VL : window.VL);

    const log = (msg) => {
        const el = document.getElementById('vl4-auto-log');
        const t = new Date().toTimeString().slice(0, 8);
        if (el) el.textContent = `[${t}] ${msg}`;
        console.log(`[VL4-Auto] ${msg}`);
    };

    const inGame = () => {
        const s = getS(), r = getR();
        return typeof window.cmd === 'function' && !!(s && s.fac && r && r.ready);
    };

    const isBusyEvent = () => {
        if (typeof vlTkS !== 'undefined' && vlTkS) return true;
        if (typeof vlDuS !== 'undefined' && vlDuS) return true;
        const r = getR();
        if (r && /^(tk|wb|gb|vd)$/.test(r.vlZone)) return true;
        return false;
    };

    function getMainSkillRangePx() {
        const s = getS();
        const skObj = typeof SK !== 'undefined' ? SK : window.SK;
        if (s && skObj && s.main && skObj[s.main]) {
            const sk = skObj[s.main];
            const raw = sk.range || sk.rng || sk.dist || sk.r || 0;
            if (raw > 0) return raw < 30 ? raw * U_ : raw;
        }
        return 220;
    }

    // ==================== 0. ĐỔI BỘ ĐỒ & DANH HIỆU THÀNH TỰU ====================
    function equipTitleByName(targetName) {
        if (!inGame()) return;
        const key = norm(targetName);
        const found = cachedAchList.find(a => Array.isArray(a) && norm(a[1]).includes(key) && a[7]);
        if (found) {
            window.cmd('dy', { a: 'title', id: found[0] });
            log(`🏷️ Đã đổi danh hiệu: ${found[1]}`);
        } else {
            window.cmd('dy', { a: 'st' });
            setTimeout(() => {
                const retry = cachedAchList.find(a => Array.isArray(a) && norm(a[1]).includes(key) && a[7]);
                if (retry) {
                    window.cmd('dy', { a: 'title', id: retry[0] });
                    log(`🏷️ Đã đổi danh hiệu: ${retry[1]}`);
                }
            }, 900);
        }
    }

    function updateQuickGearBtn() {
        const btn = document.getElementById('vl4-quick-bd');
        if (!btn) return;
        const s = getS();
        const curSet = (s && s.bdN) ? 2 : 1;
        btn.textContent = `👕 Bộ ${curSet}`;
        btn.title = curSet === 1 ? 'Đang mặc Bộ 1 · Bấm để đổi Bộ 2 + Sát Thần' : 'Đang mặc Bộ 2 · Bấm để đổi Bộ 1 + Kim Long Chi Chủ';
        btn.style.background = curSet === 2 ? '#991b1b' : '#1e3a8a';
    }

    function switchGearAndTitle(targetSet = 'toggle') {
        if (!inGame()) return false;
        const s = getS();
        const curSet = s.bdN ? 2 : 1;
        const nextSet = targetSet === 'toggle' ? (curSet === 1 ? 2 : 1) : targetSet;

        if (curSet !== nextSet) {
            window.cmd('bd', {});
            log(`👕 Đổi sang Bộ đồ ${nextSet}...`);
        }

        const titleName = nextSet === 2 ? 'sát thần' : 'kim long chi chủ';
        setTimeout(() => {
            equipTitleByName(titleName);
            updateQuickGearBtn();
        }, 400);
        return true;
    }

    // ==================== 1. GIAO DIỆN PANEL ====================
    function renderWaypointsUI() {
        const el = document.getElementById('vl4-wp-list');
        if (!el) return;
        const r = getR();
        const z = r && r.vlZone ? String(r.vlZone) : '';
        const list = (z && cfg.waypoints[z]) || [];
        if (!list.length) {
            el.textContent = 'Chưa lưu tọa độ nào cho map này';
            return;
        }
        el.textContent = `Đã lưu (${list.length}): ` + list.map((p, i) => `#${i + 1}(${p.x},${p.y})`).join(' → ');
    }

    function buildUI() {
        const old = document.getElementById('vl4-auto-panel');
        if (old) old.remove();

        const savedPos = (() => {
            try { return JSON.parse(localStorage.getItem(POS_KEY) || '{}'); } catch { return {}; }
        })();

        const panel = document.createElement('div');
        panel.id = 'vl4-auto-panel';
        panel.style.cssText = `
            position:fixed; z-index:999998; width:295px;
            top:${savedPos.top || '8px'}; left:${savedPos.left || '8px'};
            background:rgba(18,20,24,0.94); color:#e5e7eb;
            border:1px solid #38bdf8; border-radius:8px;
            font-family:system-ui,-apple-system,sans-serif; font-size:12px;
            box-shadow:0 8px 20px rgba(0,0,0,0.6); user-select:none;
        `;

        panel.innerHTML = `
            <div id="vl4-auto-hdr" style="display:flex;justify-content:space-between;align-items:center;padding:7px 10px;border-bottom:1px solid #374151;cursor:move;background:rgba(255,255,255,0.04);border-radius:8px 8px 0 0;">
                <strong style="color:#38bdf8;">⚔️ VL4 Auto v3.7</strong>
                <div style="display:flex;align-items:center;gap:5px;">
                    <button id="vl4-quick-bd" style="background:#1e3a8a;color:#fff;border:none;border-radius:4px;padding:2px 7px;cursor:pointer;font-size:11px;font-weight:600;">👕 Bộ 1</button>
                    <button id="vl4-auto-min" style="background:#374151;color:#fff;border:none;border-radius:4px;padding:1px 6px;cursor:pointer;">${cfg.min ? '+' : '−'}</button>
                </div>
            </div>
            <div id="vl4-auto-body" style="padding:8px 10px;display:${cfg.min ? 'none' : 'flex'};flex-direction:column;gap:5px;max-height:82vh;overflow-y:auto;">
                <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-farm" ${cfg.farm ? 'checked' : ''}> Tự chọn Map đúng cấp & bật Auto</label>
                <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-ch" ${cfg.ch ? 'checked' : ''}> Tự chuyển Kênh ít người (1 lần/map)</label>

                <div style="background:#111827;padding:6px 8px;border-radius:6px;border:1px solid #374151;display:flex;flex-direction:column;gap:4px;">
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#4ade80;font-weight:600;">
                        <input type="checkbox" id="chk-patrol" ${cfg.patrol ? 'checked' : ''}> Tự đánh & chạy tọa độ (Helper)
                    </label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#fbbf24;font-size:11.5px;padding-left:16px;">
                        <input type="checkbox" id="chk-skipBoss" ${cfg.skipBoss ? 'checked' : ''}> Bỏ qua Boss Hoàng Kim
                    </label>
                    <div style="display:flex;align-items:center;justify-content:space-between;gap:6px;padding-left:16px;font-size:11.5px;">
                        <label style="display:flex;align-items:center;gap:5px;cursor:pointer;color:#a5f3fc;">
                            <input type="checkbox" id="chk-radiusOn" ${cfg.radiusOn ? 'checked' : ''}> Quét quái quanh tâm (ô):
                        </label>
                        <input type="number" id="inp-radiusVal" min="1" max="60" value="${cfg.radiusVal}" style="width:46px;background:#1f2937;color:#fff;border:1px solid #4b5563;border-radius:4px;padding:1px 4px;font-size:11.5px;text-align:center;">
                    </div>
                    <div style="display:flex;gap:5px;margin-top:2px;">
                        <button id="btn-wp-add" style="flex:1;background:#1e3a8a;color:#fff;border:none;border-radius:4px;padding:4px 6px;cursor:pointer;font-size:11px;">📍 Lưu tọa độ</button>
                        <button id="btn-wp-clr" style="background:#7f1d1d;color:#fecaca;border:none;border-radius:4px;padding:4px 8px;cursor:pointer;font-size:11px;">🗑 Xóa</button>
                    </div>
                    <div id="vl4-wp-list" style="font-size:10.5px;color:#9ca3af;line-height:1.35;word-break:break-word;">Chưa lưu tọa độ nào cho map này</div>
                </div>

                <div style="background:#111827;padding:6px 8px;border-radius:6px;border:1px solid #374151;display:flex;flex-direction:column;gap:4px;">
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-datau" ${cfg.datau ? 'checked' : ''}> Tự trả & nhận Dã Tẩu (về map/kênh cũ)</label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#60a5fa;font-size:11.5px;padding-left:16px;">
                        <input type="checkbox" id="chk-datauEvBlue" ${cfg.datauEvBlue ? 'checked' : ''}> Tự đổi đồ xanh sự kiện (đầy tự bán lọc)
                    </label>
                </div>

                <div style="background:#111827;padding:6px 8px;border-radius:6px;border:1px solid #374151;display:flex;flex-direction:column;gap:4px;">
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-daily" ${cfg.daily ? 'checked' : ''}> Tự Điểm danh · NV ngày · Vòng quay</label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#fcd34d;font-size:11.5px;padding-left:16px;">
                        <input type="checkbox" id="chk-spinPaid" ${cfg.spinPaid ? 'checked' : ''}> Quay hết lượt (cả tốn Phúc Duyên)
                    </label>
                </div>

                <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-hoadang" ${cfg.hoadang ? 'checked' : ''}> Tự giải Hoa Đăng (tự học + Kim Dung)</label>

                <div style="background:#111827;padding:6px 8px;border-radius:6px;border:1px solid #374151;display:flex;flex-direction:column;gap:4px;">
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-bosstg" ${cfg.bosstg ? 'checked' : ''}> Tự vào Boss Thế Giới</label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="chk-bossbang" ${cfg.bossbang ? 'checked' : ''}> Tự vào Boss Bang</label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#93c5fd;font-size:11.5px;padding-left:16px;">
                        <input type="checkbox" id="chk-bossSet2" ${cfg.bossSet2 ? 'checked' : ''}> Đổi Bộ 2 + Sát Thần (xong về Bộ 1)
                    </label>
                </div>

                <div style="background:#111827;padding:6px 8px;border-radius:6px;border:1px solid #374151;display:flex;flex-direction:column;gap:4px;">
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#f87171;font-weight:600;">
                        <input type="checkbox" id="chk-tongkim" ${cfg.tongkim ? 'checked' : ''}> Tự báo danh Tống Kim
                    </label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#fca5a5;font-size:11.5px;padding-left:16px;">
                        <input type="checkbox" id="chk-tkSet2" ${cfg.tkSet2 ? 'checked' : ''}> Đổi Bộ 2 + Sát Thần (xong về Bộ 1)
                    </label>
                    <label style="display:flex;align-items:center;gap:6px;cursor:pointer;color:#fca5a5;font-size:11.5px;padding-left:16px;">
                        <input type="checkbox" id="chk-tkAutoKite" ${cfg.tkAutoKite ? 'checked' : ''}> Tự đánh & giữ khoảng cách ≥ tầm chiêu
                    </label>
                </div>

                <div id="vl4-auto-log" style="margin-top:2px;padding:6px;background:#111827;border-radius:4px;font-size:11px;color:#93c5fd;border:1px solid #1f2937;word-break:break-word;">Đang chờ vào game...</div>
            </div>
        `;
        document.body.appendChild(panel);

        document.getElementById('vl4-quick-bd').onclick = () => switchGearAndTitle('toggle');

        ['farm', 'ch', 'patrol', 'skipBoss', 'radiusOn', 'datau', 'datauEvBlue', 'daily', 'spinPaid', 'hoadang', 'bosstg', 'bossbang', 'bossSet2', 'tongkim', 'tkSet2', 'tkAutoKite'].forEach(k => {
            const el = document.getElementById(`chk-${k}`);
            if (el) el.onchange = (e) => {
                cfg[k] = e.target.checked;
                saveCfg();
                if ((k === 'daily' || k === 'spinPaid') && cfg.daily && inGame()) window.cmd('dy', { a: 'st' });
                if (k === 'patrol' && cfg.patrol) wpIdx = 0;
            };
        });

        document.getElementById('inp-radiusVal').onchange = (e) => {
            cfg.radiusVal = Math.min(60, Math.max(1, Math.floor(+e.target.value || 12)));
            e.target.value = cfg.radiusVal;
            saveCfg();
        };

        document.getElementById('btn-wp-add').onclick = () => {
            if (!inGame()) return;
            const r = getR(), h = getH();
            if (!r || !r.vlZone || !h) return;
            const z = String(r.vlZone);
            const x = Math.round(h.x / U_);
            const y = Math.round(h.y / U_);
            if (!cfg.waypoints[z]) cfg.waypoints[z] = [];
            cfg.waypoints[z].push({ x, y });
            saveCfg();
            renderWaypointsUI();
            log(`📍 Đã lưu tọa độ #${cfg.waypoints[z].length}: (${x}, ${y})`);
        };

        document.getElementById('btn-wp-clr').onclick = () => {
            const r = getR();
            const z = r && r.vlZone ? String(r.vlZone) : '';
            if (!z) return;
            delete cfg.waypoints[z];
            wpIdx = 0;
            saveCfg();
            renderWaypointsUI();
            log('🗑 Đã xóa toàn bộ tọa độ map hiện tại');
        };

        const btnMin = document.getElementById('vl4-auto-min');
        const body = document.getElementById('vl4-auto-body');
        btnMin.onclick = () => {
            cfg.min = !cfg.min;
            body.style.display = cfg.min ? 'none' : 'flex';
            btnMin.textContent = cfg.min ? '+' : '−';
            saveCfg();
        };

        const hdr = document.getElementById('vl4-auto-hdr');
        let drag = null;
        hdr.addEventListener('pointerdown', (e) => {
            if (e.target.tagName === 'BUTTON') return;
            const r = panel.getBoundingClientRect();
            drag = { dx: e.clientX - r.left, dy: e.clientY - r.top };
            hdr.setPointerCapture(e.pointerId);
        });
        hdr.addEventListener('pointermove', (e) => {
            if (!drag) return;
            panel.style.left = Math.max(0, Math.min(window.innerWidth - 60, e.clientX - drag.dx)) + 'px';
            panel.style.top = Math.max(0, Math.min(window.innerHeight - 40, e.clientY - drag.dy)) + 'px';
        });
        hdr.addEventListener('pointerup', () => {
            if (!drag) return;
            drag = null;
            try { localStorage.setItem(POS_KEY, JSON.stringify({ left: panel.style.left, top: panel.style.top })); } catch {}
        });
    }

    // ==================== 2. AUTO MAP, KÊNH (1 LẦN/MAP) & ĐỔI LẠI BỘ 1 SAU BOSS ====================
    let lastZoneSwitch = 0;
    let lastChZone = '';
    let wasInBossZone = false;

    function tickMapAndChannel() {
        if (!inGame() || daTauRunning) return;
        const s = getS(), r = getR(), w = getW();
        const curZone = String(r.vlZone || '');
        updateQuickGearBtn();

        const inBossNow = curZone === 'wb' || curZone === 'gb';
        if (wasInBossZone && !inBossNow && cfg.bossSet2 && s && s.bdN) {
            switchGearAndTitle(1);
            log('👕 Rời bản đồ Boss → Đổi lại Bộ 1 + Kim Long Chi Chủ');
        }
        wasInBossZone = inBossNow;

        if (isBusyEvent()) return;
        const now = Date.now();

        if (curZone !== lastChZone) renderWaypointsUI();

        if (cfg.farm && now - lastZoneSwitch > 15000 && w && Array.isArray(w.zones)) {
            const lv = s.lvl || s.lv || 1;
            const best = w.zones.filter(z => lv >= z.lo).pop();
            if (best && String(best.id) !== curZone) {
                lastZoneSwitch = now;
                window.cmd('zone', { id: String(best.id) });
                log(`🗺️ Chuyển map: ${best.n} (Lv ${lv})`);
                setTimeout(() => window.cmd('opt', { k: 'auto', v: 1 }), 1200);
                return;
            }
            if (!cfg.patrol && s.au && !s.au.fight) {
                window.cmd('opt', { k: 'auto', v: 1 });
            }
        }

        if (curZone && curZone !== lastChZone) {
            if (curZone === '53') {
                lastChZone = curZone;
                return;
            }
            const chs = r.chs;
            const curCh = r.ch;
            if (Array.isArray(chs) && chs.length > 1 && curCh >= 1) {
                lastChZone = curZone;
                if (cfg.ch) {
                    const curCnt = chs[curCh - 1] ?? 999;
                    let minCnt = curCnt;
                    let bestCh = curCh;
                    chs.forEach((cnt, idx) => {
                        if (cnt < minCnt) { minCnt = cnt; bestCh = idx + 1; }
                    });
                    if (bestCh !== curCh && minCnt < curCnt) {
                        window.cmd('ch', { n: bestCh });
                        log(`📡 Vào map mới → Đổi Kênh ${bestCh} (${minCnt} người)`);
                    }
                }
            }
        }
    }

    // ==================== 3. AUTO TỰ ĐÁNH & QUÉT BÁN KÍNH QUANH TÂM ====================
    let wpIdx = 0;
    let lastGoAt = 0;
    let lastTgtId = 0;

    function isGoldenBoss(e) {
        return !!(e && (e.cls === 'boss' || e.goldBoss || /Hoàng Kim/i.test(e.n || '')));
    }

    function tickPatrol() {
        if (!cfg.patrol || !inGame() || isBusyEvent() || daTauRunning) return;
        const r = getR(), h = getH(), s = getS();
        if (!r || !h || r.vlZone === '53') return;

        const z = String(r.vlZone);
        const wps = cfg.waypoints[z] || [];
        const enemies = Array.isArray(r.enemies) ? r.enemies : [];
        const now = Date.now();

        // CHẾ ĐỘ 1: Quét quái trong bán kính quanh tâm tọa độ đã lưu & chạy tới vừa đủ tầm chiêu
        if (cfg.radiusOn && wps.length >= 1) {
            const center = wps[0];
            const cx = center.x * U_;
            const cy = center.y * U_;
            const radPx = Math.max(1, cfg.radiusVal || 12) * U_;
            const skillRange = getMainSkillRangePx();

            // Tìm quái sống nằm trong bán kính radPx tính từ TÂM, ưu tiên gần nhân vật nhất
            let target = null;
            let minHeroD = Infinity;
            for (const e of enemies) {
                if (!e || e.dead || e.dead2) continue;
                if (cfg.skipBoss && isGoldenBoss(e)) continue;
                const distFromCenter = Math.hypot(e.x - cx, e.y - cy);
                if (distFromCenter <= radPx) {
                    const distFromHero = Math.hypot(e.x - h.x, e.y - h.y);
                    if (distFromHero < minHeroD) {
                        minHeroD = distFromHero;
                        target = e;
                    }
                }
            }

            if (target) {
                if (s.au && !s.au.fight) window.cmd('opt', { k: 'auto', v: 1 });
                if (lastTgtId !== target.uid) {
                    lastTgtId = target.uid;
                    window.cmd('tgt', { id: target.uid });
                }

                // Nếu nhân vật đang xa hơn tầm chiêu -> chạy lại gần vừa đủ tầm đánh (85% tầm chiêu)
                if (minHeroD > skillRange && now - lastGoAt > 600) {
                    const dx = h.x - target.x;
                    const dy = h.y - target.y;
                    const len = Math.max(1, Math.hypot(dx, dy));
                    const stopDist = Math.max(32, skillRange * 0.85);
                    const gx = target.x + (dx / len) * stopDist;
                    const gy = target.y + (dy / len) * stopDist;
                    lastGoAt = now;
                    window.cmd('go', { x: gx / U_, y: gy / U_ });
                }
                return;
            }

            // Không có quái trong bán kính -> quay về tâm chờ quái hồi
            lastTgtId = 0;
            if (Math.hypot(cx - h.x, cy - h.y) > 48 && now - lastGoAt > 1500) {
                lastGoAt = now;
                window.cmd('go', { x: center.x, y: center.y });
                log(`🏃 Sạch quái trong bán kính → Về tâm (${center.x}, ${center.y})`);
            }
            return;
        }

        // CHẾ ĐỘ 2: Chạy tuần tra qua lại giữa nhiều tọa độ đã lưu
        let nearest = null;
        let minD = 360;
        for (const e of enemies) {
            if (!e || e.dead || e.dead2) continue;
            if (cfg.skipBoss && isGoldenBoss(e)) continue;
            const d = Math.hypot(e.x - h.x, e.y - h.y);
            if (d < minD) { minD = d; nearest = e; }
        }

        if (nearest) {
            if (s.au && !s.au.fight) window.cmd('opt', { k: 'auto', v: 1 });
            if (lastTgtId !== nearest.uid) {
                lastTgtId = nearest.uid;
                window.cmd('tgt', { id: nearest.uid });
            }
            return;
        }

        lastTgtId = 0;
        if (!wps.length) return;

        if (wpIdx >= wps.length) wpIdx = 0;
        let wp = wps[wpIdx];
        if (Math.hypot(wp.x * U_ - h.x, wp.y * U_ - h.y) < 48) {
            wpIdx = (wpIdx + 1) % wps.length;
            wp = wps[wpIdx];
        }

        if (now - lastGoAt > 1500) {
            lastGoAt = now;
            window.cmd('go', { x: wp.x, y: wp.y });
            log(`🏃 Sạch cụm → Chạy tới #${wpIdx + 1} (${wp.x}, ${wp.y})`);
        }
    }

    // ==================== 4. TỐNG KIM: TỰ ĐÁNH & GIỮ KHOẢNG CÁCH >= TẦM CHIÊU CHÍNH ====================
    let lastTkMove = 0;
    let lastTkTgt = 0;

    function tickTongKimKite() {
        if (!cfg.tkAutoKite || !inGame()) return;
        const r = getR(), h = getH(), s = getS(), vl = getVL();
        if (!r || !h || !vl || r.vlZone !== 'tk') return;
        if (typeof vlTkS === 'undefined' || !vlTkS || vlTkS.ph !== 1) return;

        let nearest = null;
        let minD = Infinity;
        vl.ents.forEach(e => {
            if (!e || !e.pl || e.uid === vl.meU || e.dead2) return;
            const sd = vlTkS.ids && vlTkS.ids[e.uid];
            if (!sd || sd === vlTkS.side) return;
            const d = Math.hypot(e.x - h.x, e.y - h.y);
            if (d < minD) { minD = d; nearest = e; }
        });

        if (!nearest) return;

        if (s.au && !s.au.fight) window.cmd('opt', { k: 'auto', v: 1 });
        if (lastTkTgt !== nearest.uid) {
            lastTkTgt = nearest.uid;
            window.cmd('tgt', { id: nearest.uid });
        }

        const safeRange = getMainSkillRangePx();
        const now = Date.now();
        if (now - lastTkMove < 400) return;

        if (minD < safeRange) {
            const dx = h.x - nearest.x;
            const dy = h.y - nearest.y;
            const len = Math.max(1, Math.hypot(dx, dy));
            const targetDist = safeRange + 25;
            const tx = nearest.x + (dx / len) * targetDist;
            const ty = nearest.y + (dy / len) * targetDist;
            lastTkMove = now;
            window.cmd('go', { x: tx / U_, y: ty / U_ });
        }
    }

    // ==================== 5. AUTO DÃ TẨU (+ TỰ ĐỔI ĐỒ XANH SỰ KIỆN) ====================
    let daTauRunning = false;
    let lastEvBlueAt = 0;

    function getInvCountAndMax(s) {
        const cnt = (s.vinv || s.inv || []).length;
        const max = typeof invMax === 'function' ? invMax() : (60 + 10 * (s.bag || 0));
        return { cnt, max };
    }

    async function tickDaTau() {
        if (!cfg.datau || daTauRunning || !inGame() || isBusyEvent()) return;
        const s = getS(), r = getR();
        const q = s.qc;
        if (!q) return;

        const needTake = (!q.took || q.kind < 0) && ((s.lvl || s.lv || 0) >= 30 || (s.reset || 0) > 0);
        const isDone = q.took && q.kind >= 0 && q.have >= q.need;

        if (cfg.datauEvBlue && q.took && q.kind >= 0 && !isDone) {
            const taskTxt = norm((r.qc && r.qc.t) || '');
            if (/đồ xanh/.test(taskTxt) && (s.evTok || 0) >= 30) {
                const now = Date.now();
                if (now - lastEvBlueAt < 900) return;
                lastEvBlueAt = now;

                const { cnt, max } = getInvCountAndMax(s);
                if (cnt >= max - 1) {
                    window.cmd('vj');
                    log(`🧹 Rương đầy (${cnt}/${max}) → Tự bán theo bộ lọc`);
                    return;
                }

                window.cmd('evb', { i: 2 });
                log(`🏮 Đổi đồ xanh sự kiện cho Dã Tẩu (${q.have}/${q.need})`);
                return;
            }
        }

        if (!needTake && !isDone) return;

        daTauRunning = true;
        try {
            const prevZone = String(r.vlZone || '');
            const prevCh = r.ch || 1;
            const wasInTown = prevZone === '53';

            if (!wasInTown) {
                log(`📜 Dã Tẩu: Về thành (lưu map ${prevZone} · K${prevCh})`);
                window.cmd('town', { go: 1 });
                await sleep(1500);
            }

            if (isDone) {
                log(`📜 Trả Dã Tẩu bước ${q.step} (Cả 3 / EXP)`);
                window.cmd('qc', { a: 'claim', p: 'xp' });
                await sleep(1200);
            }

            log('📜 Nhận nhiệm vụ Dã Tẩu mới...');
            window.cmd('qc', { a: 'take' });
            await sleep(1200);

            if (!wasInTown && prevZone) {
                lastChZone = prevZone;
                log(`📜 Quay lại map cũ (${prevZone})...`);
                window.cmd('zone', { id: prevZone });
                await sleep(1800);

                const curR = getR();
                if (curR && prevCh && curR.ch !== prevCh) {
                    window.cmd('ch', { n: prevCh });
                    log(`📡 Trở lại Kênh cũ: Kênh ${prevCh}`);
                    await sleep(1000);
                }
            }
        } finally {
            daTauRunning = false;
        }
    }

    // ==================== 6. AUTO DAILY ====================
    let lastDailyAct = 0;

    function processDaily(m) {
        if (m && Array.isArray(m.ach)) cachedAchList = m.ach;
        if (!cfg.daily || !m || !inGame()) return;
        const now = Date.now();
        if (now - lastDailyAct < 1200) return;

        if (!m.sign) {
            lastDailyAct = now;
            window.cmd('dy', { a: 'sign' });
            log(`📅 Đã điểm danh ngày ${m.next || ''}`);
            return;
        }

        if (Array.isArray(m.dq)) {
            for (let i = 0; i < DQ_TARGETS.length; i++) {
                const row = m.dq[i];
                if (row && !row[1] && row[0] >= DQ_TARGETS[i]) {
                    lastDailyAct = now;
                    window.cmd('dy', { a: 'dq', i });
                    log(`🎁 Nhận thưởng NV ngày #${i + 1}`);
                    return;
                }
            }
        }

        const s = getS();
        const maxSpins = cfg.spinPaid ? 6 : 1;
        if (typeof m.spin === 'number' && m.spin < maxSpins) {
            const isFree = m.spin < 1;
            const cost = m.cost || 0;
            const pd = (s && (s.pd || (s.rw && s.rw.fd))) || 0;
            if (isFree || pd >= cost) {
                if (now - lastDailyAct < 3800) {
                    setTimeout(() => processDaily(m), 3800 - (now - lastDailyAct));
                    return;
                }
                lastDailyAct = Date.now();
                window.cmd('dy', { a: 'spin' });
                log(`🎡 Quay vòng quay lượt ${m.spin + 1}/${maxSpins} ${isFree ? '(miễn phí)' : `(${cost} PD)`}`);
            }
        }
    }

    // ==================== 7. BỘ CÂU HỎI HOA ĐĂNG + DOM FALLBACK ====================
    const KIM_DUNG_CHARS = {
        'quách tĩnh': 'anh hùng xạ điêu', 'hoàng dung': 'anh hùng xạ điêu', 'dương khang': 'anh hùng xạ điêu',
        'mục niệm từ': 'anh hùng xạ điêu', 'âu dương phong': 'anh hùng xạ điêu', 'hồng thất công': 'anh hùng xạ điêu',
        'hoàng dược sư': 'anh hùng xạ điêu', 'chu bá thông': 'anh hùng xạ điêu', 'mai siêu phong': 'anh hùng xạ điêu',
        'dương quá': 'thần điêu hiệp lữ', 'tiểu long nữ': 'thần điêu hiệp lữ', 'lý mạc sầu': 'thần điêu hiệp lữ',
        'kim luân pháp vương': 'thần điêu hiệp lữ', 'quách tương': 'thần điêu hiệp lữ', 'quách phù': 'thần điêu hiệp lữ',
        'trương vô kỵ': 'ỷ thiên đồ long ký', 'triệu mẫn': 'ỷ thiên đồ long ký', 'chu chỉ nhược': 'ỷ thiên đồ long ký',
        'tiểu chiêu': 'ỷ thiên đồ long ký', 'tạ tốn': 'ỷ thiên đồ long ký', 'trương tam phong': 'ỷ thiên đồ long ký',
        'ân tố tố': 'ỷ thiên đồ long ký', 'trương thúy sơn': 'ỷ thiên đồ long ký', 'diệt tuyệt sư thái': 'ỷ thiên đồ long ký',
        'kiều phong': 'thiên long bát bộ', 'tiêu phong': 'thiên long bát bộ', 'đoàn dự': 'thiên long bát bộ',
        'hư trúc': 'thiên long bát bộ', 'vương ngữ yên': 'thiên long bát bộ', 'mộ dung phục': 'thiên long bát bộ',
        'a châu': 'thiên long bát bộ', 'a tử': 'thiên long bát bộ', 'thiên sơn đồng lão': 'thiên long bát bộ',
        'lệnh hồ xung': 'tiếu ngạo giang hồ', 'nhậm doanh doanh': 'tiếu ngạo giang hồ', 'đông phương bất bại': 'tiếu ngạo giang hồ',
        'nhạc bất quần': 'tiếu ngạo giang hồ', 'phong thanh dương': 'tiếu ngạo giang hồ', 'lâm bình chi': 'tiếu ngạo giang hồ',
        'nhạc linh san': 'tiếu ngạo giang hồ', 'nhậm ngã hành': 'tiếu ngạo giang hồ',
        'vi tiểu bảo': 'lộc đỉnh ký', 'song nhi': 'lộc đỉnh ký', 'a kha': 'lộc đỉnh ký', 'kiến ninh': 'lộc đỉnh ký',
        'trần cận nam': 'lộc đỉnh ký', 'ngao bái': 'lộc đỉnh ký',
        'hồ phỉ': 'tuyết sơn phi hồ', 'miêu nhân phụng': 'tuyết sơn phi hồ', 'trình linh tố': 'phi hồ ngoại truyện',
        'viên tử y': 'phi hồ ngoại truyện', 'hồ nhất đao': 'tuyết sơn phi hồ',
        'trần gia lạc': 'thư kiếm ân cừu lục', 'hoắc thanh đồng': 'thư kiếm ân cừu lục', 'hương hương công chúa': 'thư kiếm ân cừu lục',
        'viên thừa chí': 'bích huyết kiếm', 'hạ thanh thanh': 'bích huyết kiếm', 'kim xà lang quân': 'bích huyết kiếm',
        'địch vân': 'liên thành quyết', 'thích phương': 'liên thành quyết',
        'thạch phá thiên': 'hiệp khách hành', 'đinh đang': 'hiệp khách hành',
        'lý văn tú': 'bạch mã khiếu tây phong', 'tiêu trung tuệ': 'uyên ương đao'
    };

    function solveHoaDang(q, choices) {
        if (!q || !Array.isArray(choices) || !choices.length) return 0;
        const qn = norm(q);

        const findChoice = (kw) => {
            if (!kw) return -1;
            const k = norm(kw);
            return choices.findIndex(c => {
                const cn = norm(c);
                return cn === k || cn.includes(k) || k.includes(cn);
            });
        };

        if (learnedQz[qn]) {
            const idx = findChoice(learnedQz[qn]);
            if (idx >= 0) return idx;
        }

        for (const [charName, novel] of Object.entries(KIM_DUNG_CHARS)) {
            if (qn.includes(charName)) {
                const idx = findChoice(novel);
                if (idx >= 0) return idx;
            }
        }

        const KHAC = { kim: 'mộc', mộc: 'thổ', thổ: 'thủy', thủy: 'hỏa', hỏa: 'kim' };
        const SINH = { kim: 'thủy', thủy: 'mộc', mộc: 'hỏa', hỏa: 'thổ', thổ: 'kim' };
        const BI_KHAC = { mộc: 'kim', thổ: 'mộc', thủy: 'thổ', hỏa: 'thủy', kim: 'hỏa' };

        if (/khắc|sinh/.test(qn)) {
            const elMatch = qn.match(/(kim|mộc|thủy|hỏa|thổ)/);
            if (elMatch) {
                const el = elMatch[1];
                let ans = null;
                if (/bị.*khắc|sợ/.test(qn)) ans = BI_KHAC[el];
                else if (/khắc/.test(qn)) ans = KHAC[el];
                else if (/sinh/.test(qn)) ans = SINH[el];
                const idx = findChoice(ans);
                if (idx >= 0) return idx;
            }
        }

        const FAC_EL = {
            'thiếu lâm': 'kim', 'thiên vương': 'kim',
            'đường môn': 'mộc', 'ngũ độc': 'mộc',
            'nga my': 'thủy', 'thúy yên': 'thủy',
            'cái bang': 'hỏa', 'thiên nhẫn': 'hỏa',
            'võ đang': 'thổ', 'côn lôn': 'thổ'
        };
        if (/hệ|ngũ hành/.test(qn)) {
            for (const [facName, el] of Object.entries(FAC_EL)) {
                if (qn.includes(facName)) {
                    const idx = findChoice(el);
                    if (idx >= 0) return idx;
                }
            }
        }

        const facObj = typeof FAC !== 'undefined' ? FAC : window.FAC;
        const skObj  = typeof SK !== 'undefined' ? SK : window.SK;
        if (facObj && skObj) {
            for (const f of Object.values(facObj)) {
                for (const sid of (f.skills || [])) {
                    const sk = skObj[sid];
                    if (sk && sk.n && qn.includes(norm(sk.n))) {
                        const idx = findChoice(f.n.replace(/\s*(phái|môn|giáo|bang)$/i, ''));
                        if (idx >= 0) return idx;
                    }
                }
            }
        }

        return Math.floor(Math.random() * choices.length);
    }

    const answeredQz = new Set();

    // Lớp dự phòng DOM: quét trực tiếp #qzBox mỗi giây để chắc chắn trả lời & tự học
    function tickHoaDangDom() {
        const box = document.getElementById('qzBox');
        if (!box || box.hidden) return;
        const qEl = box.querySelector('.qq');
        if (!qEl) return;
        const qText = qEl.textContent.trim();
        if (!qText) return;

        // Tự học từ nút đáp án đúng (.ok)
        const okBtn = box.querySelector('.qa button.ok');
        if (okBtn) {
            const ansText = okBtn.textContent.replace(/^[A-D]\.\s*/i, '').trim();
            const qKey = norm(qText);
            if (ansText && learnedQz[qKey] !== ansText) {
                learnedQz[qKey] = ansText;
                saveQzBank();
                log(`🧠 Đã học Hoa Đăng: ${ansText}`);
            }
            return;
        }

        if (!cfg.hoadang) return;
        const btns = Array.from(box.querySelectorAll('.qa button[data-qa]:not(:disabled)'));
        if (!btns.length) return;

        const qKey = norm(qText);
        if (answeredQz.has(qKey)) return;
        answeredQz.add(qKey);

        const choices = btns.map(b => b.textContent.replace(/^[A-D]\.\s*/i, '').trim());
        const choice = solveHoaDang(qText, choices);
        const targetBtn = btns[choice] || btns[0];

        setTimeout(() => {
            if (targetBtn && !targetBtn.disabled && targetBtn.isConnected) {
                targetBtn.click();
                log(`🏮 Hoa Đăng (DOM): chọn ${'ABCD'[choice]} (${choices[choice] || ''})`);
            }
        }, 1200 + Math.floor(Math.random() * 1200));
    }

    // ==================== 8. HOOK SỰ KIỆN ====================
    let hooked = false;
    let lastWbJoin = 0;
    let lastGbJoin = 0;
    let lastTkJoin = 0;
    let silentTkPoll = false;

    function joinWithOptionalSet2(useSet2, joinCmd, label) {
        const s = getS();
        if (useSet2 && s && !s.bdN) {
            switchGearAndTitle(2);
            setTimeout(() => {
                joinCmd();
                log(`⚔️ Đã tự động tham chiến ${label}!`);
            }, 1300);
        } else {
            joinCmd();
            log(`⚔️ Đã tự động tham chiến ${label}!`);
        }
    }

    function installHooks() {
        if (hooked) return;
        if (typeof window.dyState !== 'function' || typeof window.wbState !== 'function' || typeof window.gbState !== 'function' || typeof window.qzState !== 'function') {
            setTimeout(installHooks, 1000);
            return;
        }
        hooked = true;

        const origDyState = window.dyState;
        window.dyState = function (m) {
            origDyState.apply(this, arguments);
            setTimeout(() => processDaily(m), 400);
        };

        if (typeof window.dyBadge === 'function') {
            const origDyBadge = window.dyBadge;
            window.dyBadge = function (n) {
                origDyBadge.apply(this, arguments);
                if (cfg.daily && n > 0 && inGame()) setTimeout(() => window.cmd('dy', { a: 'st' }), 800);
            };
        }

        const origWbState = window.wbState;
        window.wbState = function (m) {
            origWbState.apply(this, arguments);
            if (!cfg.bosstg || !m || !m.open || !inGame()) return;
            const s = getS(), r = getR();
            const can = ((s.lvl || s.lv || 0) >= (m.minLv || 0)) || ((s.reset || 0) > 0);
            if (can && r.vlZone !== 'wb' && Date.now() - lastWbJoin > 15000) {
                lastWbJoin = Date.now();
                joinWithOptionalSet2(cfg.bossSet2, () => window.cmd('wb', { a: 'join' }), 'Boss Thế Giới');
            }
        };

        const origGbState = window.gbState;
        window.gbState = function (m) {
            origGbState.apply(this, arguments);
            if (!cfg.bossbang || !m || !m.open || !m.hasG || !inGame()) return;
            const s = getS(), r = getR();
            const can = ((s.lvl || s.lv || 0) >= (m.minLv || 0)) || ((s.reset || 0) > 0);
            if (can && r.vlZone !== 'gb' && Date.now() - lastGbJoin > 15000) {
                lastGbJoin = Date.now();
                joinWithOptionalSet2(cfg.bossSet2, () => window.cmd('gb', { a: 'join' }), 'Boss Bang');
            }
        };

        const origQzState = window.qzState;
        window.qzState = function (m) {
            origQzState.apply(this, arguments);
            if (!m || !m.q || !Array.isArray(m.c)) return;

            if (m.open === 2 && typeof m.ok === 'number' && m.c[m.ok]) {
                const qKey = norm(m.q);
                if (learnedQz[qKey] !== m.c[m.ok]) {
                    learnedQz[qKey] = m.c[m.ok];
                    saveQzBank();
                    log(`🧠 Đã học Hoa Đăng: ${m.c[m.ok]}`);
                }
                return;
            }

            if (!cfg.hoadang || m.open !== 1 || typeof window.cmd !== 'function') return;
            const qKey = norm(m.q);
            if (answeredQz.has(qKey)) return;
            answeredQz.add(qKey);

            const choice = solveHoaDang(m.q, m.c);
            setTimeout(() => {
                window.cmd('qz', { a: 'ans', i: m.i, c: choice });
                log(`🏮 Hoa Đăng câu ${m.i + 1}: chọn ${'ABCD'[choice]} (${m.c[choice] || ''})`);
            }, 1200 + Math.floor(Math.random() * 1200));
        };

        if (typeof window.vlTk === 'function') {
            const origVlTk = window.vlTk;
            window.vlTk = function (m) {
                if (m && m.s === 'info' && silentTkPoll) {
                    silentTkPoll = false;
                    const can = cfg.tongkim && m.on && m.ph === 0 && (m.myReset >= m.reset) && !m.in && !m.left;
                    if (can && inGame() && Date.now() - lastTkJoin > 30000) {
                        lastTkJoin = Date.now();
                        joinWithOptionalSet2(cfg.tkSet2, () => window.cmd('tk', { a: 'join' }), 'Tống Kim');
                    }
                    return;
                }

                origVlTk.apply(this, arguments);

                if (m && m.s === 'out' && cfg.tkSet2 && inGame()) {
                    setTimeout(() => {
                        const s = getS();
                        if (s && s.bdN) {
                            switchGearAndTitle(1);
                            log('👕 Rời Tống Kim → Đổi lại Bộ 1 + Kim Long Chi Chủ');
                        }
                    }, 2500);
                }
            };
        }

        const waitReady = setInterval(() => {
            if (!inGame()) return;
            clearInterval(waitReady);
            renderWaypointsUI();
            updateQuickGearBtn();
            log(`✅ Đã kết nối game (v3.7 · đã học ${Object.keys(learnedQz).length} câu Hoa Đăng)`);
            window.cmd('dy', { a: 'st' });
        }, 1000);
    }

    // ==================== 9. VÒNG LẶP CHÍNH ====================
    function pollEvents() {
        if (!inGame()) return;
        const r = getR();
        if (cfg.bosstg && r.vlZone !== 'wb') window.cmd('wb', { a: 'st' });
        if (cfg.bossbang && r.vlZone !== 'gb') window.cmd('gb', { a: 'st' });
        if (cfg.tongkim && r.vlZone !== 'tk' && !(typeof vlTkS !== 'undefined' && vlTkS)) {
            silentTkPoll = true;
            window.cmd('tk', { a: 'st' });
            setTimeout(() => { silentTkPoll = false; }, 3000);
        }
    }

    function boot() {
        buildUI();
        installHooks();
        setInterval(tickMapAndChannel, 3000);
        setInterval(tickPatrol, 600);
        setInterval(tickTongKimKite, 400);
        setInterval(tickDaTau, 1200);
        setInterval(tickHoaDangDom, 800);
        setInterval(pollEvents, 60000);
        setInterval(() => {
            if (cfg.daily && inGame()) window.cmd('dy', { a: 'st' });
        }, 10 * 60 * 1000);
    }

    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', boot);
    } else {
        boot();
    }
})();
