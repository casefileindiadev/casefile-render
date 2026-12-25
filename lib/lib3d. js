// lib3d.js — shared 3D helpers for CaseFile India | Dev scenes.
// Goal: every new clip starts at the current quality level AND builds fast.
// Import map in scene.html must map "three" and "three/addons/".
import * as THREE from 'three';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';
export { THREE, RoundedBoxGeometry };

// ---------- seeded RNG (identical textures every render) ----------
export function makeRng(seed = 1234567) {
  let s = seed % 2147483647; if (s <= 0) s += 2147483646;
  return () => (s = (s * 16807) % 2147483647) / 2147483647;
}
export const clamp01 = v => Math.min(1, Math.max(0, v));
export const smooth = v => { v = clamp01(v); return v * v * (3 - 2 * v); };
export const lerp = (a, b, t) => a + (b - a) * t;

// ---------- renderer / environment (playbook §1–2) ----------
export function setupRenderer(canvas, w = 810, h = 1440, exposure = 1.05) {
  const r = new THREE.WebGLRenderer({ canvas, antialias: true });
  r.setSize(w, h, false); r.setPixelRatio(1);
  r.shadowMap.enabled = true;
  r.shadowMap.type = THREE.PCFSoftShadowMap; // falls back to PCF on three 0.188, harmless
  r.outputColorSpace = THREE.SRGBColorSpace;
  r.toneMapping = THREE.ACESFilmicToneMapping;
  r.toneMappingExposure = exposure;
  return r;
}
export function setupEnvironment(renderer, scene, intensity = 0.22) {
  const pmrem = new THREE.PMREMGenerator(renderer);
  scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
  scene.environmentIntensity = intensity;
}

// ---------- procedural canvas textures (playbook §5) ----------
export function makeTex(w, h, draw, { srgb = true, repeat = null } = {}) {
  const c = document.createElement('canvas'); c.width = w; c.height = h;
  draw(c.getContext('2d'), w, h);
  const t = new THREE.CanvasTexture(c);
  if (srgb) t.colorSpace = THREE.SRGBColorSpace;
  t.anisotropy = 8;
  if (repeat) { t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(repeat[0], repeat[1]); }
  return t;
}
export function noiseCanvas(rng, base, speckA, speckB, n = 22000) {
  return (g, w, h) => {
    g.fillStyle = base; g.fillRect(0, 0, w, h);
    for (let i = 0; i < n; i++) {
      g.fillStyle = rng() < 0.5 ? speckA : speckB;
      g.globalAlpha = 0.12 + rng() * 0.5;
      g.fillRect(rng() * w, rng() * h, 1 + rng() * 2, 1 + rng() * 2);
    }
    g.globalAlpha = 1;
  };
}
// Wet asphalt: colour + roughness (dark = smooth puddle = reflective) + bump
export function asphaltMaps(rng, repeat = [3, 30]) {
  const map = makeTex(512, 512, (g, w, h) => {
    noiseCanvas(rng, '#171a20', '#232833', '#0c0e12', 26000)(g, w, h);
    for (let i = 0; i < 26; i++) { // damp patches / stains
      const x = rng() * w, y = rng() * h, r = 30 + rng() * 110;
      const gr = g.createRadialGradient(x, y, 0, x, y, r);
      gr.addColorStop(0, 'rgba(6,8,12,0.55)'); gr.addColorStop(1, 'rgba(6,8,12,0)');
      g.fillStyle = gr; g.beginPath(); g.arc(x, y, r, 0, 7); g.fill();
    }
    g.strokeStyle = 'rgba(0,0,0,0.5)'; g.lineWidth = 3; // cracks
    for (let i = 0; i < 7; i++) {
      g.beginPath(); let x = rng() * w, y = rng() * h; g.moveTo(x, y);
      for (let k = 0; k < 6; k++) { x += (rng() - 0.5) * 90; y += rng() * 60; g.lineTo(x, y); }
      g.stroke();
    }
  }, { repeat });
  const roughnessMap = makeTex(512, 512, (g, w, h) => {
    g.fillStyle = '#8a8a8a'; g.fillRect(0, 0, w, h); // mid roughness base
    for (let i = 0; i < 34; i++) { // puddles: near-black = mirror-smooth
      const x = rng() * w, y = rng() * h, r = 26 + rng() * 120;
      const gr = g.createRadialGradient(x, y, 0, x, y, r);
      gr.addColorStop(0, 'rgba(8,8,8,0.96)'); gr.addColorStop(0.75, 'rgba(30,30,30,0.85)');
      gr.addColorStop(1, 'rgba(90,90,90,0)');
      g.fillStyle = gr; g.beginPath(); g.ellipse(x, y, r, r * 0.55, rng() * 3, 0, 7); g.fill();
    }
  }, { srgb: false, repeat });
  const bumpMap = makeTex(256, 256, noiseCanvas(rng, '#808080', '#a8a8a8', '#585858', 16000),
    { srgb: false, repeat: [repeat[0] * 4, repeat[1] * 4] });
  return { map, roughnessMap, bumpMap };
}
// Building facade: same canvas as map + emissiveMap so windows glow free
export function buildingTex(rng, { cols = 6, rows = 9, wall = '#232733', litRatio = 0.42,
                                   warm = '#ffd9a0', cool = '#bfe0ff' } = {}) {
  return makeTex(384, 512, (g, w, h) => {
    const grad = g.createLinearGradient(0, 0, 0, h);
    grad.addColorStop(0, wall); grad.addColorStop(1, '#14161d');
    g.fillStyle = grad; g.fillRect(0, 0, w, h);
    for (let i = 0; i < 5000; i++) {
      g.fillStyle = rng() < 0.5 ? 'rgba(255,255,255,0.05)' : 'rgba(0,0,0,0.16)';
      g.fillRect(rng() * w, rng() * h, 2, 2);
    }
    const cw = w / cols, ch = h / rows;
    for (let x = 0; x < cols; x++) for (let y = 0; y < rows; y++) {
      const px = x * cw + cw * 0.22, py = y * ch + ch * 0.2, pw = cw * 0.56, ph = ch * 0.58;
      const lit = rng() < litRatio;
      g.fillStyle = lit ? (rng() < 0.78 ? warm : cool) : '#0d1017';
      g.globalAlpha = lit ? 0.55 + rng() * 0.45 : 1;
      g.fillRect(px, py, pw, ph);
      g.globalAlpha = 1;
      g.strokeStyle = 'rgba(0,0,0,0.55)'; g.lineWidth = 2; g.strokeRect(px, py, pw, ph);
      if (lit && rng() < 0.5) { g.fillStyle = 'rgba(60,40,20,0.55)'; g.fillRect(px, py, pw * rng() * 0.7, ph); }
    }
  });
}
export function fabricTex(rng, base, stripe = null) {
  return makeTex(256, 256, (g, w, h) => {
    g.fillStyle = base; g.fillRect(0, 0, w, h);
    for (let y = 0; y < h; y += 3) { g.fillStyle = 'rgba(0,0,0,0.13)'; g.fillRect(0, y, w, 1); }
    for (let x = 0; x < w; x += 3) { g.fillStyle = 'rgba(255,255,255,0.05)'; g.fillRect(x, 0, 1, h); }
    for (let i = 0; i < 2600; i++) {
      g.fillStyle = rng() < 0.5 ? 'rgba(0,0,0,0.18)' : 'rgba(255,255,255,0.07)';
      g.fillRect(rng() * w, rng() * h, 2, 1);
    }
    if (stripe) { g.fillStyle = stripe; g.fillRect(0, h * 0.62, w, 10); g.fillRect(0, h * 0.7, w, 4); }
  }, { repeat: [2, 2] });
}

// ---------- materials (playbook §4 table) ----------
export const matPaint = (color, rough = 0.34) => new THREE.MeshPhysicalMaterial({
  color, roughness: rough, metalness: 0.08, clearcoat: 0.65, clearcoatRoughness: 0.28 });
export const matMetal = (color, rough = 0.42) => new THREE.MeshStandardMaterial({
  color, roughness: rough, metalness: 0.88 });
export const matMatte = (color, rough = 0.9) => new THREE.MeshStandardMaterial({
  color, roughness: rough, metalness: 0.0 });
export const matSkin = (color = 0xc68863) => new THREE.MeshPhysicalMaterial({
  color, roughness: 0.58, metalness: 0, sheen: 0.35, sheenColor: 0xffd9b0 });
export const matGlass = (color = 0x9fc4d8, opacity = 0.32) => new THREE.MeshPhysicalMaterial({
  color, roughness: 0.08, metalness: 0.1, transparent: true, opacity,
  clearcoat: 1, clearcoatRoughness: 0.06, side: THREE.DoubleSide });

// ---------- sky dome + glow sprites (playbook §6) ----------
export function skyDome({ horizon = '#1b2a44', mid = '#0d1626', zenith = '#050914',
                          glowColor = '#7fa8d8', glowDir = new THREE.Vector3(-0.4, 0.35, -1) } = {}) {
  const mat = new THREE.ShaderMaterial({
    side: THREE.BackSide, depthWrite: false, fog: false,
    uniforms: {
      cH: { value: new THREE.Color(horizon) }, cM: { value: new THREE.Color(mid) },
      cZ: { value: new THREE.Color(zenith) }, cG: { value: new THREE.Color(glowColor) },
      gDir: { value: glowDir.clone().normalize() },
    },
    vertexShader: 'varying vec3 vW; void main(){ vW=(modelMatrix*vec4(position,1.0)).xyz;' +
      ' gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.0); }',
    fragmentShader: `varying vec3 vW; uniform vec3 cH,cM,cZ,cG,gDir;
      void main(){ vec3 d=normalize(vW); float y=clamp(d.y,-0.08,1.0);
        vec3 c=mix(cH,cM,smoothstep(0.0,0.24,y)); c=mix(c,cZ,smoothstep(0.2,0.75,y));
        float s=max(dot(d,gDir),0.0);
        c+=cG*(pow(s,18.0)*0.34+pow(s,220.0)*0.9);
        gl_FragColor=vec4(c,1.0); }`,
  });
  return new THREE.Mesh(new THREE.SphereGeometry(320, 28, 16), mat);
}
let _glowTex = null;
export function glowTexture() {
  if (_glowTex) return _glowTex;
  _glowTex = makeTex(128, 128, (g, w, h) => {
    const gr = g.createRadialGradient(64, 64, 0, 64, 64, 64);
    gr.addColorStop(0, 'rgba(255,255,255,1)'); gr.addColorStop(0.25, 'rgba(255,255,255,0.42)');
    gr.addColorStop(0.6, 'rgba(255,255,255,0.12)'); gr.addColorStop(1, 'rgba(255,255,255,0)');
    g.fillStyle = gr; g.fillRect(0, 0, w, h);
  });
  return _glowTex;
}
export function addGlow(parent, pos, scale, color = 0xffd9a0, opacity = 0.55) {
  const s = new THREE.Sprite(new THREE.SpriteMaterial({
    map: glowTexture(), color, transparent: true, opacity,
    blending: THREE.AdditiveBlending, depthWrite: false }));
  s.position.copy(pos); s.scale.setScalar(scale); parent.add(s); return s;
}
// Elongated additive streak on wet ground = fake reflection of a light source.
// Long axis points along +Z (toward/away from camera travel); rotate as needed.
export function wetStreak(parent, x, z, len, wid, color, opacity = 0.34, y = 0.015) {
  const tex = makeTex(64, 256, (g, w, h) => {
    const gr = g.createLinearGradient(0, 0, 0, h);
    gr.addColorStop(0, 'rgba(255,255,255,0.95)'); gr.addColorStop(0.35, 'rgba(255,255,255,0.4)');
    gr.addColorStop(1, 'rgba(255,255,255,0)');
    g.fillStyle = gr;
    // broken shimmer columns
    for (let i = 0; i < 46; i++) {
      const cx = 6 + Math.random() * (w - 12), ww = 2 + Math.random() * 7;
      g.globalAlpha = 0.25 + Math.random() * 0.75;
      g.fillRect(cx - ww / 2, Math.random() * 26, ww, h * (0.45 + Math.random() * 0.55));
    }
  });
  const m = new THREE.Mesh(new THREE.PlaneGeometry(wid, len),
    new THREE.MeshBasicMaterial({ map: tex, color, transparent: true, opacity,
      blending: THREE.AdditiveBlending, depthWrite: false }));
  m.rotation.x = -Math.PI / 2; m.position.set(x, y, z); parent.add(m); return m;
}
export function lightPool(parent, x, z, radius, color = 0xffc98a, opacity = 0.3, y = 0.012) {
  const m = new THREE.Mesh(new THREE.CircleGeometry(radius, 28),
    new THREE.MeshBasicMaterial({ map: glowTexture(), color, transparent: true, opacity,
      blending: THREE.AdditiveBlending, depthWrite: false }));
  m.rotation.x = -Math.PI / 2; m.position.set(x, y, z); parent.add(m); return m;
}

// ---------- geometry helpers ----------
export function rbox(w, h, d, r, mat) {
  const m = new THREE.Mesh(new RoundedBoxGeometry(w, h, d, 3, Math.min(r, Math.min(w, h, d) / 2.01)), mat);
  m.castShadow = true; m.receiveShadow = true; return m;
}
export function box(w, h, d, mat) {
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
  m.castShadow = true; m.receiveShadow = true; return m;
}
export function ball(r, mat, sx = 1, sy = 1, sz = 1, seg = 26) {
  const m = new THREE.Mesh(new THREE.SphereGeometry(r, seg, Math.round(seg * 0.75)), mat);
  m.scale.set(sx, sy, sz); m.castShadow = true; m.receiveShadow = true; return m;
}
// Capsule limb between two points (arms, legs, struts, poles)
export function limb(a, b, r, mat) {
  const A = new THREE.Vector3(...a), B = new THREE.Vector3(...b);
  const dir = B.clone().sub(A), len = dir.length();
  const m = new THREE.Mesh(new THREE.CapsuleGeometry(r, Math.max(0.01, len - r * 1.2), 5, 14), mat);
  m.position.copy(A).add(B).multiplyScalar(0.5);
  m.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), dir.normalize());
  m.castShadow = true; m.receiveShadow = true; return m;
}
export function tube(points, r, mat, seg = 40) {
  const curve = new THREE.CatmullRomCurve3(points.map(p => new THREE.Vector3(...p)));
  const m = new THREE.Mesh(new THREE.TubeGeometry(curve, seg, r, 8), mat);
  m.castShadow = true; return m;
}

// ---------- rain (deterministic in t) ----------
export function makeRain(rng, { count = 2400, area = [26, 15, 44], color = 0xaecbe8, opacity = 0.4 } = {}) {
  const tex = makeTex(16, 64, (g, w, h) => {
    const gr = g.createLinearGradient(0, 0, 0, h);
    gr.addColorStop(0, 'rgba(255,255,255,0)'); gr.addColorStop(0.5, 'rgba(255,255,255,0.9)');
    gr.addColorStop(1, 'rgba(255,255,255,0)');
    g.fillStyle = gr; g.fillRect(6, 0, 4, h);
  });
  const pos = new Float32Array(count * 3), seed = new Float32Array(count * 2);
  for (let i = 0; i < count; i++) {
    seed[i * 2] = rng(); seed[i * 2 + 1] = rng();
    pos[i * 3] = (rng() - 0.5) * area[0];
    pos[i * 3 + 1] = rng() * area[1];
    pos[i * 3 + 2] = (rng() - 0.5) * area[2];
  }
  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.BufferAttribute(pos, 3));
  const pts = new THREE.Points(geo, new THREE.PointsMaterial({
    map: tex, color, size: 0.34, transparent: true, opacity, depthWrite: false,
    blending: THREE.AdditiveBlending, sizeAttenuation: true }));
  pts.frustumCulled = false;
  return {
    points: pts,
    update(t, center) {
      const p = geo.attributes.position.array;
      for (let i = 0; i < count; i++) {
        const fall = (seed[i * 2] * area[1] + t * (7.5 + seed[i * 2 + 1] * 3.5)) % area[1];
        p[i * 3 + 1] = area[1] - fall;
        p[i * 3] += Math.sin(t * 0.7 + seed[i * 2] * 20) * 0.0006; // wind sway
      }
      geo.attributes.position.needsUpdate = true;
      pts.position.set(center.x, 0, center.z);
    },
  };
}
// Expanding splash rings on wet ground (deterministic in t)
export function makeSplashes(rng, { count = 220, area = [15, 40] } = {}) {
  const tex = makeTex(64, 64, (g) => {
    g.strokeStyle = 'rgba(255,255,255,0.95)'; g.lineWidth = 5;
    g.beginPath(); g.arc(32, 32, 24, 0, 7); g.stroke();
    g.strokeStyle = 'rgba(255,255,255,0.4)'; g.lineWidth = 3;
    g.beginPath(); g.arc(32, 32, 14, 0, 7); g.stroke();
  });
  const geo = new THREE.PlaneGeometry(0.16, 0.16);
  const mat = new THREE.MeshBasicMaterial({ map: tex, transparent: true, opacity: 0.5,
    depthWrite: false, blending: THREE.AdditiveBlending, color: 0xbdd6ee });
  const inst = new THREE.InstancedMesh(geo, mat, count);
  inst.frustumCulled = false;
  const seeds = Array.from({ length: count }, () => ({
    x: (rng() - 0.5) * area[0], z: (rng() - 0.5) * area[1], ph: rng(), sp: 0.9 + rng() * 0.9 }));
  const dummy = new THREE.Object3D();
  return {
    mesh: inst,
    update(t, center) {
      seeds.forEach((s, i) => {
        const life = (t * s.sp + s.ph) % 1;
        dummy.position.set(center.x + s.x, 0.02, center.z + Math.round((s.z) / area[1]) * 0 + s.z);
        dummy.rotation.set(-Math.PI / 2, 0, 0);
        const sc = 0.35 + life * 1.5;
        dummy.scale.set(sc, sc, sc);
        dummy.updateMatrix(); inst.setMatrixAt(i, dummy.matrix);
      });
      inst.instanceMatrix.needsUpdate = true;
    },
  };
}

// ---------- camera rig: eased dolly + handheld micro-noise ----------
export function cameraAt(camera, t, from, to, lookFrom, lookTo, dur = 8, handheld = 0.035) {
  const k = smooth(t / dur);
  const p = new THREE.Vector3().lerpVectors(from, to, k);
  p.x += Math.sin(t * 1.7) * handheld + Math.sin(t * 4.3) * handheld * 0.35;
  p.y += Math.sin(t * 2.3 + 1.2) * handheld * 0.7;
  camera.position.copy(p);
  const look = new THREE.Vector3().lerpVectors(lookFrom, lookTo, k);
  look.x += Math.sin(t * 1.3) * handheld * 0.5;
  camera.lookAt(look);
}
