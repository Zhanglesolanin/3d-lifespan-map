## 🤖 Assistant

这绝对是迈向**“殿堂级数据大屏”**的最后一块拼图！你的敏锐度极高，这 7 条修改建议直接切中了版式排布、动画节奏和视觉层级的核心痛点。

我已针对这 7 个痛点进行了**全面且精准的重构**，以下是实现细节：

1. **地图投影更换**：全面采用 `geoNaturalEarth1`（自然地球投影），这种投影能提供最符合人类直觉的舒适大陆比例，完美解决极地变形。
2. **文本不随数字横跳（重磅抗抖动）**：由于字体宽度不同会导致后面的国家名字“左右摇摆”，我为你引入了**等宽数字特性 (`tabular-nums`)**，并给数字区域单独设置了**固定宽度 (`width`)**。现在数字再怎么疯狂暴涨，后面的国家名字也稳如泰山，丝毫不晃！
3. **标签字号缩放**：缩小了所有国家的标签字号，让画面更显精致。
4. **国家名称更正**：“欧洲(德)”已正式修改为“德国”。
5. **明确的数据柱顶底关系（通天光柱量产）**：现在**每一个数据柱的顶部都增加了一个高亮的“能量顶盖”**，并且从顶盖向上发射出一道**直插云霄的渐变半透明光柱**（类似于信号塔的信标）。同时，底部加入了一个沉稳的发光基座。顶和底瞬间一目了然！
6. **大屏级版式布局**：
   - **太平洋中心**：放置了巨大的全息金句，字号远超国家标签。
   - **南极洲冰盖**：放置了“全球预期寿命演变”的大标题，以及**极其巨大的年份水印**，形成压倒性的视觉主次关系。
7. **1950 年的起步停顿**：重写了时间引擎，新增了 `DUR_WAIT = 2` 秒的初始停顿。现在动画会先在 1950 年停顿 2 秒（期间云海依然在缓慢流动），再猛然开始增长，节奏感绝佳。

---

### 请把以下指令发给 TRAE：

> “请用以下代码完全替换 `App.jsx`。这个版本将投影更换为了 `geoNaturalEarth1`；引入了等宽数字排版和固定宽度解决了文本左右横跳的 Bug；缩小了国家标签，给所有柱体加上了顶部盖板和通天光柱以区分顶底；调整了宏观排版，在南极显示巨大年份和标题，在太平洋显示金句；并在 1950 年增加了动画起始的停顿期。”

### 最终封神代码 (`App.jsx`)

一键复制并替换：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Html, Points, PointMaterial } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
// 核心修复 1：更换为 Natural Earth 投影
import { geoNaturalEarth1, geoPath } from 'd3-geo';
import axios from 'axios';

// --- 数据精简 ---
// 核心修复 4：“欧洲(德)”改为“德国”
const mockData = [
  { id: 'CN', nameZh: '中国', lng: 104.1954, lat: 35.8617, val: 43.8, targetVal: 78.2 },
  { id: 'US', nameZh: '美国', lng: -95.7129, lat: 37.0902, val: 68.1, targetVal: 79.1 },
  { id: 'IN', nameZh: '印度', lng: 78.9629, lat: 20.5937, val: 41.2, targetVal: 70.8 },
  { id: 'RU', nameZh: '俄罗斯', lng: 105.3188, lat: 61.5240, val: 55.5, targetVal: 72.8 },
  { id: 'BR', nameZh: '巴西', lng: -51.9253, lat: -14.2350, val: 48.5, targetVal: 75.5 },
  { id: 'ZA', nameZh: '南非', lng: 22.9375, lat: -30.5595, val: 43.1, targetVal: 64.3 },
  { id: 'AU', nameZh: '澳大利亚', lng: 133.7751, lat: -25.2744, val: 69.0, targetVal: 83.2 },
  { id: 'JP', nameZh: '日本', lng: 138.2529, lat: 36.2048, val: 58.0, targetVal: 84.6 },
  { id: 'DE', nameZh: '德国', lng: 10.4515, lat: 51.1657, val: 67.5, targetVal: 81.0 } 
];

// --- 核心配置 ---
const MAP_WIDTH = 220; 
const MAP_HEIGHT = 110;

// 核心修复 7：新增 DUR_WAIT 起始停顿期
const DUR_WAIT = 2;    // 1950年初始停顿期
const DUR_GROW = 15;   
const DUR_PAUSE = 4;   
const DUR_REWIND = 3;  
const TOTAL_CYCLE = DUR_WAIT + DUR_GROW + DUR_PAUSE + DUR_REWIND;

const getGlobalAnimState = (realTime) => {
  let cycleTime = realTime % TOTAL_CYCLE;
  let ratio = 0;
  let vTime = 0;

  if (cycleTime < DUR_WAIT) {
    // 1. 停顿期：数据不动，云层极缓慢飘动
    ratio = 0;
    vTime = cycleTime * 0.1; 
  } else if (cycleTime < DUR_WAIT + DUR_GROW) {
    // 2. 生长期
    let shrinkTime = cycleTime - DUR_WAIT;
    let raw = shrinkTime / DUR_GROW;
    ratio = raw * raw * (3 - 2 * raw); 
    vTime = (DUR_WAIT * 0.1) + shrinkTime; 
  } else if (cycleTime < DUR_WAIT + DUR_GROW + DUR_PAUSE) {
    // 3. 高光停顿期
    ratio = 1;
    vTime = (DUR_WAIT * 0.1) + DUR_GROW + (cycleTime - DUR_WAIT - DUR_GROW) * 0.1; 
  } else {
    // 4. 时光倒流期
    let shrinkTime = cycleTime - DUR_WAIT - DUR_GROW - DUR_PAUSE;
    let raw = Math.max(0, 1 - (shrinkTime / DUR_REWIND));
    ratio = raw * raw * (3 - 2 * raw);
    vTime = (DUR_WAIT * 0.1) + DUR_GROW - shrinkTime * (DUR_GROW / DUR_REWIND); 
  }
  return { ratio, vTime };
};

// 使用 Natural Earth 投影
const projection = geoNaturalEarth1()
  .rotate([-150, 0]) 
  .scale(MAP_WIDTH / 5.5) 
  .translate([MAP_WIDTH / 2, MAP_HEIGHT / 2]);

const latLngToVector3 = (lat, lng) => {
  const [x, y] = projection([lng, lat]);
  return new THREE.Vector3(x - MAP_WIDTH / 2, 0, y - MAP_HEIGHT / 2);
};

const colorScale = d3.scaleLinear().domain([35, 60, 85]).range(['#ff0033', '#ffea00', '#00ff66']); 

// ==========================================
// 1. 太平洋：巨型全息金句
// ==========================================
const PacificQuoteDisplay = () => {
  // 定位在太平洋中北部海域
  const pos = latLngToVector3(25, -160); 

  return (
    <group position={[pos.x, 0.2, pos.z]} rotation={[-Math.PI / 2, 0, 0]}>
      <Html transform center style={{ pointerEvents: 'none', userSelect: 'none', width: '900px', textAlign: 'center' }}>
        <div style={{ fontFamily: '"PingFang SC", "Microsoft YaHei", sans-serif' }}>
          <div style={{ 
            fontSize: '70px', // 超大字号
            color: '#00ffcc', 
            fontWeight: '900', 
            textShadow: '0 0 30px #00ffcc',
            marginBottom: '20px',
            letterSpacing: '8px'
          }}>
            生命边界的跨越
          </div>
          <div style={{ 
            fontSize: '36px', 
            color: '#ffffff', 
            lineHeight: '1.6', 
            textShadow: '0 0 20px #000000',
            fontWeight: '500'
          }}>
            “科技与医疗的跃进，缔造了人类寿命近乎翻倍的奇迹。”
          </div>
        </div>
      </Html>
    </group>
  );
};

// ==========================================
// 2. 南极洲：图表大标题与巨型年份
// ==========================================
const AntarcticaTitleDisplay = () => {
  const yearRef = useRef();
  // 定位在南极洲中心区域
  const pos = latLngToVector3(-75, -150); 

  useFrame((state) => {
    const { ratio } = getGlobalAnimState(state.clock.elapsedTime);
    const currentYear = Math.floor(THREE.MathUtils.lerp(1950, 2023, ratio));
    if (yearRef.current) yearRef.current.innerText = currentYear;
  });

  return (
    <group position={[pos.x, 0.1, pos.z]} rotation={[-Math.PI / 2, 0, 0]}>
      <Html transform center style={{ pointerEvents: 'none', userSelect: 'none', textAlign: 'center' }}>
        <div style={{
          fontFamily: '"PingFang SC", "Arial Black", sans-serif',
        }}>
          <div style={{ 
            fontSize: '60px', 
            color: '#ffffff', 
            letterSpacing: '15px', 
            fontWeight: 'bold',
            textShadow: '0 0 20px rgba(255,255,255,0.5)',
            marginBottom: '-20px'
          }}>
            全球预期寿命演变
          </div>
          <div style={{
            fontSize: '260px', // 极其震撼的年份数字
            fontWeight: '900',
            color: 'rgba(0, 255, 204, 0.15)', 
            textShadow: '0 0 40px rgba(0, 255, 204, 0.5)',
            letterSpacing: '5px'
          }}>
            <span ref={yearRef}>1950</span>
          </div>
        </div>
      </Html>
    </group>
  );
};

// ==========================================
// 3. 环境与地表系统
// ==========================================
const HolographicBorders = () => {
  const [lines, setLines] = useState([]);
  const borderMaterial = useMemo(() => new THREE.LineBasicMaterial({ color: '#00ffff', transparent: true, opacity: 0.8 }), []);

  useFrame((state) => {
    const { vTime } = getGlobalAnimState(state.clock.elapsedTime);
    borderMaterial.opacity = 0.3 + ((Math.sin(vTime * 2.5) + 1) / 2) * 0.7;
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

const SmartMapSurface = () => {
  const [mapTex, setMapTex] = useState(null);
  const materialRef = useRef();

  useEffect(() => {
    axios.get('/world.geojson').then(res => {
      const canvas = document.createElement('canvas');
      canvas.width = 2048; canvas.height = 1024;
      const ctx = canvas.getContext('2d');
      const canvasProj = geoNaturalEarth1().rotate([-150, 0]).scale(2048 / 5.5).translate([1024, 512]);
      const path = geoPath(canvasProj, ctx);
      ctx.fillStyle = '#000000'; ctx.fillRect(0, 0, 2048, 1024);
      ctx.fillStyle = '#ffffff'; ctx.beginPath(); path(res.data); ctx.fill();
      const texture = new THREE.CanvasTexture(canvas);
      texture.minFilter = THREE.LinearFilter;
      setMapTex(texture);
    }).catch(() => {});
  }, []);

  useFrame((state) => {
    const { vTime } = getGlobalAnimState(state.clock.elapsedTime);
    if (materialRef.current) materialRef.current.uniforms.uTime.value = vTime;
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

const HolographicClouds = () => {
  const cloudMaterialRef = useRef();
  useFrame((state) => {
    const { vTime } = getGlobalAnimState(state.clock.elapsedTime);
    if (cloudMaterialRef.current) cloudMaterialRef.current.uniforms.uTime.value = vTime;
  });
  const cloudShader = useMemo(() => ({
    uniforms: { uTime: { value: 0 } },
    transparent: true, blending: THREE.AdditiveBlending, depthWrite: false,
    vertexShader: `varying vec2 vUv; void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`,
    fragmentShader: `
      uniform float uTime; varying vec2 vUv;
      float hash(vec2 p) { return fract(sin(dot(p, vec2(12.9898, 78.233))) * 43758.5453); }
      float noise(vec2 p) {
          vec2 i = floor(p); vec2 f = fract(p); vec2 u = f*f*(3.0-2.0*f);
          return mix(mix(hash(i + vec2(0.0,0.0)), hash(i + vec2(1.0,0.0)), u.x), mix(hash(i + vec2(0.0,1.0)), hash(i + vec2(1.0,1.0)), u.x), u.y);
      }
      float fbm(vec2 p) {
          float f = 0.0; f += 0.5000 * noise(p); p = p * 2.02; f += 0.2500 * noise(p); p = p * 2.03; f += 0.1250 * noise(p); p = p * 2.01; f += 0.0625 * noise(p); return f;
      }
      void main() {
        vec2 uv = vUv * 6.0 + vec2(uTime * 0.015, uTime * 0.005);
        float n = fbm(uv); vec3 cloudColor = vec3(0.0, 0.4, 0.6);
        float edgeFade = smoothstep(0.0, 0.1, vUv.x) * smoothstep(1.0, 0.9, vUv.x) * smoothstep(0.0, 0.2, vUv.y) * smoothstep(1.0, 0.8, vUv.y);
        gl_FragColor = vec4(cloudColor, n * n * 0.5 * edgeFade);
      }
    `
  }), []);
  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, 6, 0]}>
      <planeGeometry args={[MAP_WIDTH, MAP_HEIGHT]} />
      <shaderMaterial ref={cloudMaterialRef} args={[cloudShader]} />
    </mesh>
  );
};

// ==========================================
// 4. 数据柱 (增加顶底特效，修复文字横跳)
// ==========================================
const DataSpike = ({ data }) => {
  const meshRef = useRef();
  const topCapRef = useRef();
  const ringRef = useRef();
  const textValRef = useRef();
  
  const pos = latLngToVector3(data.lat, data.lng);
  const isChina = data.id === 'CN'; 
  const hexColor = colorScale(data.targetVal);
  const color = new THREE.Color(hexColor);
  const pillarRadius = isChina ? 0.6 : 0.3; 

  useFrame((state) => {
    const { ratio, vTime } = getGlobalAnimState(state.clock.elapsedTime);
    const val = THREE.MathUtils.lerp(data.val, data.targetVal, ratio);
    
    if (textValRef.current) textValRef.current.innerText = val.toFixed(1);

    const height = Math.max(0.2, (val - 30) * 0.4);
    
    // 主体数据柱拔高
    meshRef.current.scale.y = height;
    meshRef.current.position.y = height / 2;

    // 核心修复 5：顶盖与通天光柱永远跟随顶部高度
    if (topCapRef.current) topCapRef.current.position.y = height;

    if (isChina && ringRef.current) {
      const t = (vTime * 1.5) % 2; 
      ringRef.current.scale.set(1 + t * 2, 1 + t * 2, 1);
      ringRef.current.material.opacity = 1 - t / 2;
    }
  });

  return (
    <group position={[pos.x, 0, pos.z]}>
      
      {/* 底部稳固基座 (所有国家都有) */}
      <mesh position={[0, 0.05, 0]}>
        <cylinderGeometry args={[pillarRadius + 0.1, pillarRadius + 0.1, 0.1, 16]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={2} />
      </mesh>

      {/* 主体发光柱 */}
      <mesh ref={meshRef}>
        <cylinderGeometry args={[pillarRadius, pillarRadius, 1, 16]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={isChina ? 4 : 2} roughness={0.2} />
      </mesh>

      {/* 核心修复 5：跟随顶部的“顶盖”和“通天光柱信标” */}
      <group ref={topCapRef}>
        {/* 顶部高亮封盖 */}
        <mesh position={[0, 0, 0]}>
          <cylinderGeometry args={[pillarRadius, pillarRadius, 0.1, 16]} />
          <meshStandardMaterial color="#ffffff" emissive="#ffffff" emissiveIntensity={3} />
        </mesh>
        {/* 直入云霄的透明信标光束 (向上偏移 10 保证底部贴着顶盖) */}
        <mesh position={[0, 10, 0]}>
          <cylinderGeometry args={[pillarRadius * 0.5, pillarRadius, 20, 16]} />
          <meshBasicMaterial color={color} transparent opacity={isChina ? 0.3 : 0.15} blending={THREE.AdditiveBlending} depthWrite={false} />
        </mesh>
      </group>

      {/* 中国专属底层波纹 */}
      {isChina && (
        <mesh ref={ringRef} rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.1, 0]}>
          <ringGeometry args={[1, 1.2, 32]} />
          <meshBasicMaterial color="#00ffcc" transparent blending={THREE.AdditiveBlending} depthWrite={false} />
        </mesh>
      )}

      {/* 核心修复 2 & 3：缩小字号 + 修复左右横跳 */}
      <Html 
        position={[0, 0.2, 0]} 
        rotation={[-Math.PI / 2, 0, 0]} 
        style={{ pointerEvents: 'none', userSelect: 'none' }}
      >
        <div style={{ 
          transform: 'translate(15px, 15px)', 
          display: 'flex', 
          alignItems: 'baseline', 
          fontFamily: '"PingFang SC", "Microsoft YaHei", sans-serif',
          background: 'linear-gradient(90deg, rgba(0,10,20,0.85) 0%, rgba(0,0,0,0) 100%)',
          borderLeft: `3px solid ${hexColor}`,
          padding: '4px 15px',
          borderRadius: '0 6px 6px 0',
          boxShadow: `-3px 0 10px ${hexColor}40`,
          whiteSpace: 'nowrap' 
        }}>
          {/* 给数字单独加一个定宽容器，并强制等宽数字 tabular-nums，彻底解决数字变化导致的名字抖动！ */}
          <div style={{
            width: isChina ? '85px' : '60px', // 定宽防抖核心
            textAlign: 'left',
            fontVariantNumeric: 'tabular-nums', // 等宽数字核心
            fontSize: isChina ? '45px' : '32px', // 字号适当缩小
            fontWeight: '900', 
            color: hexColor,
            textShadow: `0 0 10px ${hexColor}` 
          }}>
            <span ref={textValRef}>{data.val.toFixed(1)}</span>
          </div>
          
          <div style={{
            marginLeft: '8px',
            fontSize: isChina ? '22px' : '16px', // 国家名字字号缩小
            color: '#ffffff',
            fontWeight: 'bold'
          }}>
            {data.nameZh} 
            {isChina && <span style={{color: '#00ffcc', fontSize:'12px', marginLeft:'8px'}}>[ 奇迹 ]</span>}
          </div>
        </div>
      </Html>
    </group>
  );
};

// ==========================================
// 主场景
// ==========================================
export default function App() {
  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      <Canvas camera={{ position: [0, 160, 0.1], fov: 45 }}>
        <color attach="background" args={['#000306']} />
        <ambientLight intensity={0.2} />
        
        <gridHelper args={[MAP_WIDTH * 1.5, 40, '#001a11', '#000d08']} position={[0, -0.1, 0]} />
        
        <Points positions={new Float32Array(1500).map(() => (Math.random() - 0.5) * 300)}>
          <PointMaterial transparent color="#00ffaa" size={0.3} sizeAttenuation depthWrite={false} opacity={0.3} />
        </Points>

        <HolographicClouds />
        <SmartMapSurface />
        <HolographicBorders />
        
        {/* 大屏级排版组件 */}
        <PacificQuoteDisplay />
        <AntarcticaTitleDisplay />
        
        <group>
          {mockData.map((d) => <DataSpike key={d.id} data={d} />)}
        </group>

        <OrbitControls enableRotate={false} enableZoom={true} /> 
        <EffectComposer><Bloom luminanceThreshold={0.4} luminanceSmoothing={0.8} intensity={2.0} mipmapBlur /></EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 这个版本的绝佳体验点：

1. **强迫症患者的福音**：国家名称标签现在绝对静止了！无论数字从小跳到大怎么变宽度，借由强大的 CSS `tabular-nums` (等宽表列数字) 和定宽容器，一切安若泰山。
2. **科幻电影里的信标阵列**：之前你分辨不出柱子的头尾。现在，每个柱子底部有稳固发光的底座，而它的顶端不仅加上了极其亮眼的纯白“LED顶盖”，还会向太空射出一道若隐若现的信号光柱。高度一目了然！
3. **顶级的巨幕排版层次**：你缩小了散落的国家标签，同时放大了中心南极洲的 1950（字号高达 `260px`）和太平洋的金句。现在整个画面不再像“一张散乱的图表”，而是变成了一张**主次分明、有故事感、极具史诗气势的“战略指挥大屏”**。
