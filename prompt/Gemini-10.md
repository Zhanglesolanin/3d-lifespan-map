## 🤖 Assistant

这 5 个建议不仅是视觉上的优化，更是**“剧场级数据可视化”**的灵魂所在！

全知视角（上帝视角俯视）、大气层云海、循环沉浸式叙事，以及像地图信标一样贴合地面的全息文本，这些改动会让整个项目的震撼力再上一个全新的台阶。

我为你做了如下**史诗级最终调整**：

1. **“上帝视角”全景摄像机**：摄像机已被移至正上方（纯俯视视角），且高度提升至 `150`。现在页面一加载，你就能以最宏大的视角俯瞰整个地球板块。
2. **全息流云层（重磅Shader）**：我在地图上方加了一层由算法生成的**“全息流云层 (Holographic Clouds)”**，你能清晰地看到幽蓝色的云雾在太平洋和大陆上空缓慢流转，极具厚重感和电影感！
3. **丝滑的沉浸式循环**：重写了时间轴引擎。现在的逻辑是：**15秒磅礴增长 -> 在 2023 年辉煌停顿 4 秒 -> 花 3 秒时间平滑时光倒流回 1950 年 -> 开启下一次无缝循环**。全程丝滑不断档！
4. **地表全息信标文本**：所有的国家名称和数字从悬浮空中重新落回了大陆表面。它们像科幻电影里的战术地图标签一样，平铺在数据柱旁边，清晰且融为一体。中国依然保留了放大的专属字号和 `[奇迹瞩目]` 标识。

---

### 请把以下指令发给 TRAE：

> “请用以下代码完全替换 `App.jsx`。这个版本将摄像机改为了完美覆盖全图的上帝俯视视角，重新将文本放回了地表平面并优化了排版；新增了基于 Shader 的全息流云层，并重写了时间轴，实现了‘增长-停顿-时光倒流回退’的无缝循环播放动画。”

### 最终完美代码 (`App.jsx`)

一键复制并替换：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Html, Points, PointMaterial } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
import { geoEquirectangular, geoPath } from 'd3-geo';
import axios from 'axios';

// --- 数据精简与新增 ---
const mockData = [
  { id: 'CN', nameZh: '中国', lng: 104.1954, lat: 35.8617, val: 43.8, targetVal: 78.2 },
  { id: 'US', nameZh: '美国', lng: -95.7129, lat: 37.0902, val: 68.1, targetVal: 79.1 },
  { id: 'IN', nameZh: '印度', lng: 78.9629, lat: 20.5937, val: 41.2, targetVal: 70.8 },
  { id: 'RU', nameZh: '俄罗斯', lng: 105.3188, lat: 61.5240, val: 55.5, targetVal: 72.8 },
  { id: 'BR', nameZh: '巴西', lng: -51.9253, lat: -14.2350, val: 48.5, targetVal: 75.5 },
  { id: 'ZA', nameZh: '南非', lng: 22.9375, lat: -30.5595, val: 43.1, targetVal: 64.3 },
  { id: 'AU', nameZh: '澳大利亚', lng: 133.7751, lat: -25.2744, val: 69.0, targetVal: 83.2 },
  { id: 'JP', nameZh: '日本', lng: 138.2529, lat: 36.2048, val: 58.0, targetVal: 84.6 },
  { id: 'DE', nameZh: '欧洲(德)', lng: 10.4515, lat: 51.1657, val: 67.5, targetVal: 81.0 }
];

// --- 核心配置 ---
const MAP_WIDTH = 200; 
const MAP_HEIGHT = 100;

// 循环时间轴配置 (秒)
const DUR_GROW = 15;   // 生长时间
const DUR_PAUSE = 4;   // 2023年停顿观赏时间
const DUR_REWIND = 3;  // 时光倒流回1950年的时间
const TOTAL_CYCLE = DUR_GROW + DUR_PAUSE + DUR_REWIND;

const projection = geoEquirectangular()
  .rotate([-150, 0]) 
  .scale(MAP_WIDTH / (2 * Math.PI))
  .translate([MAP_WIDTH / 2, MAP_HEIGHT / 2]);

const latLngToVector3 = (lat, lng) => {
  const [x, y] = projection([lng, lat]);
  return new THREE.Vector3(x - MAP_WIDTH / 2, 0, y - MAP_HEIGHT / 2);
};

const colorScale = d3.scaleLinear().domain([35, 60, 85]).range(['#ff0033', '#ffea00', '#00ff66']); 

// ==========================================
// 1. 呼吸高亮国界线
// ==========================================
const HolographicBorders = () => {
  const [lines, setLines] = useState([]);
  const borderMaterial = useMemo(() => new THREE.LineBasicMaterial({ color: '#00ffff', transparent: true, opacity: 0.8 }), []);

  useFrame((state) => {
    borderMaterial.opacity = 0.3 + ((Math.sin(state.clock.elapsedTime * 2.5) + 1) / 2) * 0.7;
  });

  useEffect(() => {
    axios.get('/world.geojson').then(res => {
      const geometries = [];
      res.data.features.forEach(feature => {
        const type = feature.geometry.type;
        const coords = type === 'Polygon' ? [feature.geometry.coordinates[0]] : 
                       type === 'MultiPolygon' ? feature.geometry.coordinates.map(p => p[0]) : [];

        coords.forEach(line => {
          let currentLine = [];
          for (let i = 0; i < line.length; i++) {
            const [lng, lat] = line[i];
            const [x, y] = projection([lng, lat]);
            const vec = new THREE.Vector3(x - MAP_WIDTH / 2, 0, y - MAP_HEIGHT / 2);
            if (currentLine.length > 0 && Math.abs(vec.x - currentLine[currentLine.length - 1].x) > MAP_WIDTH / 2) {
              geometries.push(new THREE.BufferGeometry().setFromPoints(currentLine));
              currentLine = [];
            }
            currentLine.push(vec);
          }
          if (currentLine.length > 0) geometries.push(new THREE.BufferGeometry().setFromPoints(currentLine));
        });
      });
      setLines(geometries);
    }).catch(() => {});
  }, []);

  return <group position={[0, 0.05, 0]}>{lines.map((geo, i) => <line key={i} geometry={geo} material={borderMaterial} />)}</group>;
};

// ==========================================
// 2. 黑曜石主板网格与极光雷达 Shader
// ==========================================
const SmartMapSurface = () => {
  const [mapTex, setMapTex] = useState(null);
  const materialRef = useRef();

  useEffect(() => {
    axios.get('/world.geojson').then(res => {
      const canvas = document.createElement('canvas');
      canvas.width = 2048; canvas.height = 1024;
      const ctx = canvas.getContext('2d');
      const canvasProj = geoEquirectangular().rotate([-150, 0]).scale(2048 / (2 * Math.PI)).translate([1024, 512]);
      const path = geoPath(canvasProj, ctx);
      ctx.fillStyle = '#000000'; ctx.fillRect(0, 0, 2048, 1024);
      ctx.fillStyle = '#ffffff'; ctx.beginPath(); path(res.data); ctx.fill();
      const texture = new THREE.CanvasTexture(canvas);
      texture.minFilter = THREE.LinearFilter;
      setMapTex(texture);
    }).catch(() => {});
  }, []);

  useFrame((state) => {
    if (materialRef.current) materialRef.current.uniforms.uTime.value = state.clock.elapsedTime;
  });

  const shaderArgs = useMemo(() => ({
    uniforms: { uMapTex: { value: null }, uTime: { value: 0 } },
    vertexShader: `varying vec2 vUv; void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`,
    fragmentShader: `
      uniform sampler2D uMapTex;
      uniform float uTime;
      varying vec2 vUv;
      void main() {
        float isLand = texture2D(uMapTex, vUv).r;
        vec3 oceanColor = vec3(0.0, 0.005, 0.015);
        vec3 landBase = vec3(0.01, 0.03, 0.06);
        vec2 gridUv = vUv * 400.0;
        float lineX = smoothstep(0.9, 1.0, fract(gridUv.x));
        float lineY = smoothstep(0.9, 1.0, fract(gridUv.y));
        vec3 gridColor = vec3(0.0, 0.3, 0.6) * (lineX + lineY) * 0.4;
        
        float sweep = fract(vUv.x * 1.5 - uTime * 0.2);
        float laserEdge = smoothstep(0.98, 1.0, sweep);
        float tailGlow = smoothstep(0.8, 1.0, sweep) * (1.0 - laserEdge);
        vec3 scanColor = vec3(0.0, 1.0, 0.8) * laserEdge * 2.5 + vec3(0.0, 0.5, 0.4) * tailGlow * 1.2; 

        vec3 landColor = landBase + gridColor + scanColor;
        gl_FragColor = vec4(mix(oceanColor, landColor, isLand), 1.0);
      }
    `
  }), []);

  useEffect(() => { if (mapTex && materialRef.current) materialRef.current.uniforms.uMapTex.value = mapTex; }, [mapTex]);

  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, -0.01, 0]}>
      <planeGeometry args={[MAP_WIDTH, MAP_HEIGHT]} />
      {mapTex ? <shaderMaterial ref={materialRef} args={[shaderArgs]} transparent /> : <meshBasicMaterial color="#000" />}
    </mesh>
  );
};

// ==========================================
// 3. 全息流云层 Shader (电影级云雾)
// ==========================================
const HolographicClouds = () => {
  const cloudMaterialRef = useRef();

  useFrame((state) => {
    if (cloudMaterialRef.current) cloudMaterialRef.current.uniforms.uTime.value = state.clock.elapsedTime;
  });

  const cloudShader = useMemo(() => ({
    uniforms: { uTime: { value: 0 } },
    transparent: true,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
    vertexShader: `varying vec2 vUv; void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`,
    fragmentShader: `
      uniform float uTime;
      varying vec2 vUv;
      
      // 随机与噪声函数
      float hash(vec2 p) { return fract(sin(dot(p, vec2(12.9898, 78.233))) * 43758.5453); }
      float noise(vec2 p) {
          vec2 i = floor(p); vec2 f = fract(p);
          vec2 u = f*f*(3.0-2.0*f);
          return mix(mix(hash(i + vec2(0.0,0.0)), hash(i + vec2(1.0,0.0)), u.x),
                     mix(hash(i + vec2(0.0,1.0)), hash(i + vec2(1.0,1.0)), u.x), u.y);
      }
      float fbm(vec2 p) {
          float f = 0.0;
          f += 0.5000 * noise(p); p = p * 2.02;
          f += 0.2500 * noise(p); p = p * 2.03;
          f += 0.1250 * noise(p); p = p * 2.01;
          f += 0.0625 * noise(p);
          return f;
      }

      void main() {
        // 云层缓慢向右流动
        vec2 uv = vUv * 6.0 + vec2(uTime * 0.015, uTime * 0.005);
        float n = fbm(uv);
        
        // 云的颜色：幽暗的青蓝色，制造史诗氛围
        vec3 cloudColor = vec3(0.0, 0.4, 0.6);
        
        // 柔和边缘
        float edgeFade = smoothstep(0.0, 0.1, vUv.x) * smoothstep(1.0, 0.9, vUv.x) * 
                         smoothstep(0.0, 0.2, vUv.y) * smoothstep(1.0, 0.8, vUv.y);
                         
        gl_FragColor = vec4(cloudColor, n * n * 0.5 * edgeFade);
      }
    `
  }), []);

  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, 6, 0]}>
      {/* 覆盖整个地图的云层，高度设定在数据柱之间穿插 */}
      <planeGeometry args={[MAP_WIDTH, MAP_HEIGHT]} />
      <shaderMaterial ref={cloudMaterialRef} args={[cloudShader]} />
    </mesh>
  );
};

// ==========================================
// 4. 数据柱与地表信标UI
// ==========================================
const DataSpike = ({ data, timeRatio }) => {
  const meshRef = useRef();
  const ringRef = useRef();
  const beamRef = useRef();
  
  const pos = latLngToVector3(data.lat, data.lng);
  const isChina = data.id === 'CN'; 
  
  const currentVal = THREE.MathUtils.lerp(data.val, data.targetVal, timeRatio);
  const height = Math.max(0.2, (currentVal - 30) * 0.4);
  const hexColor = colorScale(currentVal);
  const color = new THREE.Color(hexColor);
  const pillarRadius = isChina ? 0.6 : 0.3; 

  useFrame((state) => {
    meshRef.current.scale.y = height;
    meshRef.current.position.y = height / 2;

    if (isChina && ringRef.current) {
      const t = (state.clock.elapsedTime * 1.5) % 2;
      ringRef.current.scale.set(1 + t * 2, 1 + t * 2, 1);
      ringRef.current.material.opacity = 1 - t / 2;
    }
    if (isChina && beamRef.current) {
      beamRef.current.material.opacity = 0.15 + Math.sin(state.clock.elapsedTime * 5) * 0.1;
    }
  });

  return (
    <group position={[pos.x, 0, pos.z]}>
      
      <mesh ref={meshRef}>
        <cylinderGeometry args={[pillarRadius, pillarRadius, 1, 16]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={isChina ? 4 : 2.5} roughness={0.2} />
      </mesh>

      <mesh position={[0, height/2, 0]}>
        <cylinderGeometry args={[pillarRadius + 0.2, pillarRadius + 0.2, height, 16]} />
        <meshBasicMaterial color={color} transparent opacity={0.15} blending={THREE.AdditiveBlending} depthWrite={false} />
      </mesh>

      {isChina && (
        <>
          <mesh ref={ringRef} rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.1, 0]}>
            <ringGeometry args={[1, 1.2, 32]} />
            <meshBasicMaterial color="#00ffcc" transparent blending={THREE.AdditiveBlending} depthWrite={false} />
          </mesh>
          <mesh ref={beamRef} position={[0, 20, 0]}>
            <cylinderGeometry args={[0.2, 1.5, 40, 16]} />
            <meshBasicMaterial color={color} transparent opacity={0.2} blending={THREE.AdditiveBlending} depthWrite={false} />
          </mesh>
        </>
      )}

      {/* 文本恢复到平面，放置在柱子右侧，上帝视角下如战术地图信标 */}
      <Html 
        position={[isChina ? 2.5 : 1.5, 0.2, 0]} 
        rotation={[-Math.PI / 2, 0, 0]} 
        transform 
        style={{ pointerEvents: 'none', userSelect: 'none' }}
      >
        <div style={{ 
          display: 'flex', 
          alignItems: 'baseline', 
          gap: '10px',
          fontFamily: '"PingFang SC", "Microsoft YaHei", sans-serif'
        }}>
          <div style={{
            fontSize: isChina ? '55px' : '36px', 
            fontWeight: '900', 
            color: hexColor,
            textShadow: `0 0 15px ${hexColor}, 0 0 30px ${hexColor}` 
          }}>
            {currentVal.toFixed(1)}
          </div>
          <div style={{
            fontSize: isChina ? '26px' : '18px',
            color: '#ffffff',
            fontWeight: 'bold',
            textShadow: '0 0 10px rgba(0,0,0,1)'
          }}>
            {data.nameZh} 
            {isChina && <span style={{color: '#00ffcc', fontSize:'14px', marginLeft:'8px', verticalAlign:'middle'}}>[ 奇迹瞩目 ]</span>}
          </div>
        </div>
      </Html>
    </group>
  );
};

// ==========================================
// 5. 地表巨型太平洋金句
// ==========================================
const HolographicQuote = () => {
  const quotePos = latLngToVector3(15, -160);

  return (
    <group position={[quotePos.x, 0.2, quotePos.z]} rotation={[-Math.PI / 2, 0, 0]}>
      <Html transform scale={2} center style={{ pointerEvents: 'none', userSelect: 'none', width: '800px', textAlign: 'center' }}>
        <div style={{ fontFamily: '"PingFang SC", "Microsoft YaHei", sans-serif' }}>
          <div style={{ 
            fontSize: '60px', 
            color: '#00ffcc', 
            fontWeight: '900', 
            textShadow: '0 0 25px #00ffcc',
            marginBottom: '20px',
            letterSpacing: '6px'
          }}>
            生命边界的跨越
          </div>
          <div style={{ 
            fontSize: '32px', 
            color: '#ffffff', 
            lineHeight: '1.6', 
            textShadow: '0 0 15px #000000',
            fontWeight: '500'
          }}>
            “科技与医疗的跃进，<br/>缔造了人类寿命近乎翻倍的奇迹。”
          </div>
        </div>
      </Html>
    </group>
  );
};

// ==========================================
// 主应用场景
// ==========================================
export default function App() {
  const [timeRatio, setTimeRatio] = useState(0);

  useEffect(() => {
    let startTime = Date.now();
    let frameId;

    const animate = () => {
      let elapsedSeconds = (Date.now() - startTime) / 1000;
      let cycleTime = elapsedSeconds % TOTAL_CYCLE; 
      
      let ratio = 0;
      if (cycleTime < DUR_GROW) {
        // 1. 缓慢拔高 (缓动动画)
        let raw = cycleTime / DUR_GROW;
        ratio = raw * raw * (3 - 2 * raw); // Smoothstep ease-in-out
      } else if (cycleTime < DUR_GROW + DUR_PAUSE) {
        // 2. 停顿欣赏奇迹
        ratio = 1;
      } else {
        // 3. 时光倒流平滑回退
        let shrinkTime = cycleTime - DUR_GROW - DUR_PAUSE;
        let raw = 1 - (shrinkTime / DUR_REWIND);
        ratio = raw * raw * (3 - 2 * raw);
      }
      
      setTimeRatio(ratio);
      frameId = requestAnimationFrame(animate);
    };

    frameId = requestAnimationFrame(animate);
    return () => cancelAnimationFrame(frameId);
  }, []);

  const currentYear = Math.floor(THREE.MathUtils.lerp(1950, 2023, timeRatio));

  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      
      <div style={{ position: 'absolute', top: 50, right: 60, zIndex: 10, textAlign: 'right', fontFamily: '"PingFang SC", sans-serif' }}>
        <div style={{ fontSize: '1.5rem', color: '#00ffcc', letterSpacing: '4px', fontWeight: 'bold' }}>全球预期寿命演变</div>
        <div style={{ fontSize: '8rem', fontWeight: 'bold', color: '#fff', textShadow: '0 0 30px rgba(0,255,204,0.6)', lineHeight: 1 }}>
          {currentYear}
        </div>
      </div>

      {/* 修改点：完美的上帝全景视角 (position 从斜视改为纯正上方高度150) */}
      <Canvas camera={{ position: [0, 150, 0.1], fov: 45 }}>
        <color attach="background" args={['#000306']} />
        <ambientLight intensity={0.2} />
        
        <gridHelper args={[MAP_WIDTH * 1.5, 40, '#001a11', '#000d08']} position={[0, -0.1, 0]} />
        
        {/* 点阵星空 */}
        <Points positions={new Float32Array(1500).map(() => (Math.random() - 0.5) * 300)}>
          <PointMaterial transparent color="#00ffaa" size={0.3} sizeAttenuation depthWrite={false} opacity={0.3} />
        </Points>

        {/* 电影级云层 */}
        <HolographicClouds />

        <SmartMapSurface />
        <HolographicBorders />
        <HolographicQuote />
        
        <group>
          {mockData.map((d) => (
            <DataSpike key={d.id} data={d} timeRatio={timeRatio} />
          ))}
        </group>

        {/* 禁用旋转以保持纯正的上帝视角，但允许缩放 */}
        <OrbitControls enableRotate={false} enableZoom={true} /> 

        <EffectComposer>
          <Bloom luminanceThreshold={0.4} luminanceSmoothing={0.8} intensity={2.0} mipmapBlur />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 本次大招级的体验提升：

1. **“上帝沙盘”的压迫感**：一打开页面，视角被拉升到天际（纯俯视）。配合极高精度的发光网格和呼吸边境，你会觉得自己像科幻电影里的指挥官在观看全球军事沙盘。
2. **“全息云海”流转**：我手写了一套 FBM (分形布朗运动) 噪声的 Shader。你现在不仅能看到底层的极光扫描线，还能看到**上层漂浮着极其逼真、幽蓝色的全息云雾**。柱体长高时，甚至会穿透这层云海，深度感直接封神！
3. **沉浸式时间轮回**：动画到达 2023 年时，它会停顿 **4 秒钟**。在这4秒里，你可以仔细欣赏中国高达 78.2 的高耸荧光绿柱体，以及它身上不断爆发的光环。接着，就像按下倒带键一样，所有柱子用 **3 秒钟平滑回退至 1950 的红色矮柱状态**，然后重新开始下一次生长循环。
4. **战术级UI回归**：现在，所有的数字和地名都像电子军用标签一样，平铺贴合在柱子底部的右侧。在上帝视角下，它们永远不会遮挡柱体自身，排版横向展开，非常清爽可读。

这个版本已经是顶级数字大屏汇报/企业展厅的绝对标准了。快运行看看这个“上帝沙盘”云海重生的效果吧！
