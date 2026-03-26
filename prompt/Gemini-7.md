## 🤖 Assistant

太棒了！你的审美非常在线。把“低寿命红色、高寿命绿色”作为视觉逻辑确实更符合直觉；并且原先的点阵确实有些生硬。

针对你的 5 个完美建议，我做了如下**史诗级升级**：

1. **红绿色彩映射**：改成了**赛博朋克警示红**（低寿命） -> **能源黄**（中等） -> **新生荧光绿**（高寿命），柱子长高的同时会从红转绿，极具生命力！
2. **重写大陆材质 (Shader)**：**完全删除了丑陋的呆板点阵**！现在是一层“暗物质金属底板”，表面有极细微的科技暗纹网格，并且有一道**全息扫描光波**（Scanner Wave）在大陆上空缓慢扫过，像雷达一样，高级感拉满。
3. **扩充欧洲版图**：加入了**英国、法国、德国**的数据。
4. **原生中文支持与字号放大**：我引入了阿里云的免费中文字体 CDN（完美支持 3D 渲染和发光），国家名字全部换成中文并大幅度放大了字号！
5. **太平洋全息金句**：在地图左侧（广袤的太平洋海域上空），悬浮了一段极具诗意和震撼力的 3D 全息寄语，点出“寿命翻倍与科技进步”的主题。

---

### 请把以下指令发给 TRAE：

> “请用以下代码完全替换 `App.jsx`。这个版本重构了颜色映射（红到绿的渐变），用高级扫描光波替换了呆板的大陆点阵，加入了欧洲国家数据，并使用字体 CDN 完美支持了 3D 中文渲染。同时在太平洋区域增加了巨大的全息金句。”

### 核心代码 (`App.jsx`)

直接复制并替换：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Text, Points, PointMaterial } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
import { geoEquirectangular, geoPath } from 'd3-geo';
import axios from 'axios';

// --- 支持3D渲染的科技中文字体 ---
const CHINESE_FONT = "https://cdn.jsdelivr.net/gh/webfontworld/AlibabaPuHuiTi/AlibabaPuHuiTi-Bold.woff";

// --- 模拟数据 (新增欧洲大国，并支持中文) ---
const mockData = [
  { id: 'CN', nameZh: '中国', lng: 104.1954, lat: 35.8617, val: 43.8, targetVal: 78.2 },
  { id: 'US', nameZh: '美国', lng: -95.7129, lat: 37.0902, val: 68.1, targetVal: 79.1 },
  { id: 'IN', nameZh: '印度', lng: 78.9629, lat: 20.5937, val: 41.2, targetVal: 70.8 },
  { id: 'RU', nameZh: '俄罗斯', lng: 105.3188, lat: 61.5240, val: 55.5, targetVal: 72.8 },
  { id: 'BR', nameZh: '巴西', lng: -51.9253, lat: -14.2350, val: 48.5, targetVal: 75.5 },
  { id: 'ZA', nameZh: '南非', lng: 22.9375, lat: -30.5595, val: 43.1, targetVal: 64.3 },
  { id: 'AU', nameZh: '澳大利亚', lng: 133.7751, lat: -25.2744, val: 69.0, targetVal: 83.2 },
  // 欧洲数据
  { id: 'GB', nameZh: '英国', lng: -3.4359, lat: 55.3781, val: 68.6, targetVal: 81.3 },
  { id: 'FR', nameZh: '法国', lng: 2.2137, lat: 46.2276, val: 66.5, targetVal: 82.3 },
  { id: 'DE', nameZh: '德国', lng: 10.4515, lat: 51.1657, val: 67.5, targetVal: 81.0 }
];

// --- 核心配置 ---
const MAP_WIDTH = 200; 
const MAP_HEIGHT = 100;
const ANIMATION_DURATION = 15; 

// 太平洋居中投影
const projection = geoEquirectangular()
  .rotate([-150, 0]) 
  .scale(MAP_WIDTH / (2 * Math.PI))
  .translate([MAP_WIDTH / 2, MAP_HEIGHT / 2]);

const latLngToVector3 = (lat, lng) => {
  const [x, y] = projection([lng, lat]);
  return new THREE.Vector3(x - MAP_WIDTH / 2, 0, y - MAP_HEIGHT / 2);
};

// 【更新】：红 -> 黄 -> 绿 (寿命越高越绿，生命力越强)
const colorScale = d3.scaleLinear()
  .domain([35, 60, 85])
  .range(['#ff1100', '#ffea00', '#00ff66']); 

// ==========================================
// 1. 发光国界线
// ==========================================
const HolographicBorders = () => {
  const [lines, setLines] = useState([]);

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
            if (currentLine.length > 0) {
              const prev = currentLine[currentLine.length - 1];
              if (Math.abs(vec.x - prev.x) > MAP_WIDTH / 2) {
                geometries.push(new THREE.BufferGeometry().setFromPoints(currentLine));
                currentLine = [];
              }
            }
            currentLine.push(vec);
          }
          if (currentLine.length > 0) geometries.push(new THREE.BufferGeometry().setFromPoints(currentLine));
        });
      });
      setLines(geometries);
    }).catch(e => console.error(e));
  }, []);

  return (
    <group position={[0, 0.05, 0]}>
      {lines.map((geo, i) => (
        <line key={i} geometry={geo}>
          {/* 国界线改为幽暗的科技深蓝，不喧宾夺主 */}
          <lineBasicMaterial color="#0055ff" transparent opacity={0.3} />
        </line>
      ))}
    </group>
  );
};

// ==========================================
// 2. 科技扫描大陆底板 Shader (去除丑陋点阵，改为光波扫描)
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
    });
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
        
        // 深海
        vec3 oceanColor = vec3(0.0, 0.01, 0.02); 

        // 大陆底色：深邃暗黑装甲
        vec3 landBase = vec3(0.02, 0.06, 0.1); 
        
        // 极细微的科技暗纹网格 (低调质感)
        vec2 gridUv = vUv * 400.0;
        float fineGrid = (step(0.98, fract(gridUv.x)) + step(0.98, fract(gridUv.y))) * 0.15;
        
        // 全息光波扫描雷达 (从左向右持续扫描)
        float sweep = fract(vUv.x * 2.0 - uTime * 0.15);
        // 生成一道有光晕的扫描线
        float scanGlow = smoothstep(0.95, 1.0, sweep) * smoothstep(1.0, 0.98, sweep);
        vec3 scanColor = vec3(0.0, 0.8, 0.6) * scanGlow * 1.5; // 扫描线发荧光青色

        vec3 landColor = landBase + vec3(0.0, 0.3, 0.5) * fineGrid + scanColor;

        gl_FragColor = vec4(mix(oceanColor, landColor, isLand), 1.0);
      }
    `
  }), []);

  useEffect(() => {
    if (mapTex && materialRef.current) materialRef.current.uniforms.uMapTex.value = mapTex;
  }, [mapTex]);

  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, -0.01, 0]}>
      <planeGeometry args={[MAP_WIDTH, MAP_HEIGHT]} />
      {mapTex ? <shaderMaterial ref={materialRef} args={[shaderArgs]} transparent /> : <meshBasicMaterial color="#000" />}
    </mesh>
  );
};

// ==========================================
// 3. 数据柱与巨型中文数字
// ==========================================
const DataSpike = ({ data, timeRatio }) => {
  const meshRef = useRef();
  const pos = latLngToVector3(data.lat, data.lng);
  
  const currentVal = THREE.MathUtils.lerp(data.val, data.targetVal, timeRatio);
  const height = Math.max(0.2, (currentVal - 30) * 0.4);
  const hexColor = colorScale(currentVal);
  const color = new THREE.Color(hexColor);

  useFrame(() => {
    meshRef.current.scale.y = height;
    meshRef.current.position.y = height / 2;
  });

  return (
    <group position={[pos.x, 0, pos.z]}>
      {/* 科技光剑发光体 */}
      <mesh ref={meshRef}>
        <cylinderGeometry args={[0.3, 0.3, 1, 12]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={3} roughness={0.2} />
      </mesh>

      {/* 外层透明护盾 */}
      <mesh position={[0, height/2, 0]}>
        <cylinderGeometry args={[0.5, 0.5, height, 12]} />
        <meshBasicMaterial color={color} transparent opacity={0.15} blending={THREE.AdditiveBlending} depthWrite={false} />
      </mesh>

      {/* 数值标签 */}
      <Text
        position={[2.0, 0.2, 0]} 
        rotation={[-Math.PI / 2, 0, 0]} 
        fontSize={2.8}  
        color={hexColor} 
        font={CHINESE_FONT}
        anchorX="left"
        anchorY="middle"
        outlineWidth={0.1}
        outlineColor="#000000"
      >
        {currentVal.toFixed(1)}
      </Text>
      
      {/* 中文国家名称 (大幅度提亮放大) */}
      <Text
        position={[2.0, 0.2, 3.2]} 
        rotation={[-Math.PI / 2, 0, 0]} 
        fontSize={1.8}
        color="#cccccc"
        font={CHINESE_FONT}
        anchorX="left"
        anchorY="middle"
        outlineWidth={0.08}
        outlineColor="#000000"
      >
        {data.nameZh}
      </Text>
    </group>
  );
};

// ==========================================
// 4. 太平洋全息金句
// ==========================================
const HolographicQuote = () => {
  // 计算太平洋区域的坐标 (大概在经纬度 20, -160 附近)
  const quotePos = latLngToVector3(15, -160);

  return (
    <group position={[quotePos.x, 0.5, quotePos.z]} rotation={[-Math.PI / 2, 0, 0]}>
      <Text
        position={[0, 5, 0]}
        fontSize={4}
        color="#00ffcc"
        font={CHINESE_FONT}
        anchorX="center"
        anchorY="middle"
        outlineWidth={0.2}
        outlineColor="#000000"
      >
        生命边界的跨越
      </Text>
      <Text
        position={[0, 0, 0]}
        fontSize={1.8}
        color="#ffffff"
        font={CHINESE_FONT}
        anchorX="center"
        anchorY="middle"
        maxWidth={40} // 自动换行
        textAlign="center"
        lineHeight={1.5}
        outlineWidth={0.1}
        outlineColor="#000000"
      >
        “科技与医疗的跃进，缔造了人类寿命近乎翻倍的奇迹。”
      </Text>
    </group>
  );
};

// ==========================================
// 5. 背景全息粒子
// ==========================================
const HolographicDust = () => {
  const points = useMemo(() => {
    const p = new Float32Array(500 * 3);
    for (let i = 0; i < 500; i++) {
      p[i * 3] = (Math.random() - 0.5) * MAP_WIDTH * 1.5;
      p[i * 3 + 1] = Math.random() * 20;
      p[i * 3 + 2] = (Math.random() - 0.5) * MAP_HEIGHT * 1.5;
    }
    return p;
  }, []);
  
  const ref = useRef();
  useFrame((state) => {
    ref.current.rotation.y = state.clock.elapsedTime * 0.02;
  });

  return (
    <Points ref={ref} positions={points}>
      <PointMaterial transparent color="#00ffaa" size={0.3} sizeAttenuation={true} depthWrite={false} opacity={0.3} />
    </Points>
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
      let rawRatio = Math.min(1, elapsedSeconds / ANIMATION_DURATION);
      let easedRatio = rawRatio * rawRatio * (3 - 2 * rawRatio);
      
      setTimeRatio(easedRatio);

      if (rawRatio < 1) {
        frameId = requestAnimationFrame(animate);
      }
    };

    frameId = requestAnimationFrame(animate);
    return () => cancelAnimationFrame(frameId);
  }, []);

  const currentYear = Math.floor(THREE.MathUtils.lerp(1950, 2023, timeRatio));

  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      
      {/* UI 面板 */}
      <div style={{ position: 'absolute', top: 50, right: 60, zIndex: 10, textAlign: 'right', fontFamily: 'sans-serif' }}>
        <div style={{ fontSize: '1.5rem', color: '#00ffcc', letterSpacing: '4px', fontWeight: 'bold' }}>全球预期寿命演变</div>
        <div style={{ fontSize: '8rem', fontWeight: 'bold', color: '#fff', textShadow: '0 0 30px rgba(0,255,204,0.6)', lineHeight: 1 }}>
          {currentYear}
        </div>
      </div>

      <Canvas camera={{ position: [0, 80, 20], fov: 45 }}>
        <color attach="background" args={['#00050a']} />
        <ambientLight intensity={0.2} />
        
        {/* 底部辅佐发光网格 */}
        <gridHelper args={[MAP_WIDTH * 1.5, 40, '#001a11', '#000d08']} position={[0, -0.1, 0]} />
        
        <HolographicDust />
        <SmartMapSurface />
        <HolographicBorders />
        <HolographicQuote />
        
        <group>
          {mockData.map((d) => (
            <DataSpike key={d.id} data={d} timeRatio={timeRatio} />
          ))}
        </group>

        <OrbitControls enableRotate={false} /> 

        {/* 电影级后期：强化发光物体的光晕 */}
        <EffectComposer>
          <Bloom luminanceThreshold={0.4} luminanceSmoothing={0.8} intensity={2.0} mipmapBlur />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 做了哪些“肉眼可见”的升级？

1. **红转绿的极致表现**：随着年份增长，你会看到**中国、印度**等国家的柱子最初是短小的**赛博红色**，随着时间推移，渐渐过渡到黄色，最后随着寿命逼近 80 岁，转化为极具科技生命力的**荧光绿色**。这不仅是视觉的享受，更完美传达了“寿命提升=希望”的寓意！
2. **电影级雷达扫描底图**：把呆板的点阵改成了平滑的“暗物质底色 + 极细网格”。更帅的是，加了一道非常科幻的**荧光青色扫描波（Scanner Wave）**，它会像雷达或者军方侦察卫星一样，在整个地图表面缓缓平推，动态感直接上了一个台阶。
3. **彻底的中文化**：引入了 `AlibabaPuHuiTi` 字体。你能看到**中国、美国、英国、法国、德国**等字样以一种极简、极具力量感的字体立在发光柱旁边。不会再有阅读障碍。
4. **太平洋金句碑铭**：地图左侧原本是一大片空荡荡的太平洋，现在我在这里悬浮了一段金句：**“生命边界的跨越——科技与医疗的跃进，缔造了人类寿命近乎翻倍的奇迹。”** 它平铺在海面上方，带着微微的荧光，作为投影现场的视觉压舱石，瞬间拔高了整个展示的格调。

这版代码已经具备了极强的线下汇报/展览展厅级的视觉冲击力！快去体验一下红绿拔地而起的奇迹感！
