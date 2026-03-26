## 🤖 Assistant

太棒了！你的纯白无色、只有 0.3cm 高度差的地图，在投影映射（Projection Mapping）领域简直是**最完美的顶级画布（Blank Canvas）**！

因为它是纯白的，这意味着**光打上去是什么颜色，它就是什么颜色**；0.3cm 的凸起在光影的配合下，刚好能产生非常细腻的边缘阴影（Edge Shadow），裸眼 3D 效果会极其逼真。

既然全靠我们用代码来“画”出地图、海洋和特效，那我们就彻底把它做成一个**“赛博朋克/神盾局全息指挥台”**。

这次的代码我会帮你加入：
1. **动态数字海洋（Digital Ocean）**：带有网格波纹的流动水面。
2. **全息地图边界（Holographic Borders）**：自动从网络加载世界地图数据，画出极具科技感的发光霓虹国界线。
3. **雷达扫描线（Scanner Line）**：一道横扫全球的发光光柱，扫过的地方数据更新。

### 请把以下指令发给 TRAE：

> “请帮我修改现有的 React + Three.js 项目。
> 需要安装额外的包：`axios` (用于请求地图数据)。
> 请用以下代码完全替换 `App.jsx`。这个代码实现了一个包含动态着色器海洋、全息发光国界线、全球扫描线以及数据柱的赛博朋克数据可视化场景。”

### 核心代码 (`App.jsx`)

请让 TRAE 贴入以下代码（我直接写了完整的、即插即用的版本，它会自动从网上拉取真实的地图数据进行描边）：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls } from '@react-three/drei';
import { EffectComposer, Bloom, Vignette } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
import axios from 'axios';

// --- 模拟你的预期寿命数据 (请替换为你真实的 data.json) ---
const mockData = [
  { id: 'CN', name: 'China', lng: 104.1954, lat: 35.8617, val: 78.2 },
  { id: 'US', name: 'USA', lng: -95.7129, lat: 37.0902, val: 79.1 },
  { id: 'IN', name: 'India', lng: 78.9629, lat: 20.5937, val: 70.8 },
  { id: 'ZA', name: 'South Africa', lng: 22.9375, lat: -30.5595, val: 64.3 },
  { id: 'BR', name: 'Brazil', lng: -51.9253, lat: -14.2350, val: 75.5 },
  { id: 'RU', name: 'Russia', lng: 105.3188, lat: 61.5240, val: 72.8 },
];

// --- 配置参数 ---
const MAP_WIDTH = 200; 
const MAP_HEIGHT = 100;

// 颜色比例尺
const colorScale = d3.scaleSequential([40, 85], d3.interpolateTurbo);

// 将经纬度转换为 3D 平面坐标
const latLngToVector3 = (lat, lng) => {
  const x = (lng / 180) * (MAP_WIDTH / 2);
  const z = -(lat / 90) * (MAP_HEIGHT / 2);
  return new THREE.Vector3(x, 0, z);
};

// ==========================================
// 1. 动态数字海洋 (自定义 Shader)
// ==========================================
const DigitalOcean = () => {
  const materialRef = useRef();

  useFrame((state) => {
    if (materialRef.current) {
      materialRef.current.uniforms.uTime.value = state.clock.elapsedTime;
    }
  });

  const shaderArgs = useMemo(() => ({
    uniforms: {
      uTime: { value: 0 },
      uColor: { value: new THREE.Color('#001133') }, // 深海蓝
      uGridColor: { value: new THREE.Color('#004488') } // 网格亮蓝
    },
    vertexShader: `
      varying vec2 vUv;
      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    fragmentShader: `
      uniform float uTime;
      uniform vec3 uColor;
      uniform vec3 uGridColor;
      varying vec2 vUv;
      void main() {
        // 创建流动网格
        vec2 grid = fract(vUv * 60.0 - uTime * 0.2);
        float line = step(0.95, grid.x) + step(0.95, grid.y);
        
        // 创建中心扩散的水波纹
        float dist = length(vUv - vec2(0.5));
        float ripple = sin(dist * 40.0 - uTime * 3.0) * 0.5 + 0.5;
        
        vec3 finalColor = mix(uColor, uGridColor, line * 0.5 + ripple * 0.2);
        gl_FragColor = vec4(finalColor, 1.0);
      }
    `
  }), []);

  return (
    <mesh position={[0, -0.1, 0]} rotation={[-Math.PI / 2, 0, 0]}>
      <planeGeometry args={[MAP_WIDTH * 1.5, MAP_HEIGHT * 1.5]} />
      <shaderMaterial ref={materialRef} args={[shaderArgs]} />
    </mesh>
  );
};

// ==========================================
// 2. 全息世界地图边界 (动态请求 GeoJSON 并绘制)
// ==========================================
const HolographicMap = () => {
  const [borders, setBorders] = useState([]);

  useEffect(() => {
    // 从公网拉取真实的 GeoJSON 地图数据
    axios.get('https://raw.githubusercontent.com/holtzy/D3-graph-gallery/master/DATA/world.geojson')
      .then(res => {
        const features = res.data.features;
        const lines = [];
        
        features.forEach(feature => {
          const geometry = feature.geometry;
          if (geometry.type === 'Polygon') {
            lines.push(geometry.coordinates[0]);
          } else if (geometry.type === 'MultiPolygon') {
            geometry.coordinates.forEach(polygon => lines.push(polygon[0]));
          }
        });

        // 将经纬度转换为 Three.js 的点
        const threeLines = lines.map(line => {
          const points = line.map(coord => latLngToVector3(coord[1], coord[0]));
          return new THREE.BufferGeometry().setFromPoints(points);
        });
        setBorders(threeLines);
      });
  }, []);

  return (
    <group position={[0, 0, 0]}>
      {borders.map((geo, index) => (
        <line key={index} geometry={geo}>
          <lineBasicMaterial color="#00ffff" transparent opacity={0.6} />
        </line>
      ))}
    </group>
  );
};

// ==========================================
// 3. 雷达全息扫描线
// ==========================================
const ScannerLine = () => {
  const scannerRef = useRef();

  useFrame((state) => {
    const t = state.clock.elapsedTime;
    // 扫描线在 X 轴上来回扫动
    const xPos = Math.sin(t * 0.5) * (MAP_WIDTH / 2);
    scannerRef.current.position.x = xPos;
  });

  return (
    <mesh ref={scannerRef} position={[0, 5, 0]}>
      <boxGeometry args={[1, 20, MAP_HEIGHT]} />
      <meshBasicMaterial 
        color="#00ffff" 
        transparent 
        opacity={0.15} 
        blending={THREE.AdditiveBlending}
        depthWrite={false}
      />
    </mesh>
  );
};

// ==========================================
// 4. 数据发光柱
// ==========================================
const DataSpike = ({ data }) => {
  const meshRef = useRef();
  const materialRef = useRef();
  const pos = latLngToVector3(data.lat, data.lng);
  
  // 高度和颜色
  const height = Math.max(0.5, (data.val - 40) * 0.4);
  const color = colorScale(data.val);

  useFrame(() => {
    // 让柱子有一种轻微的悬浮呼吸感
    const breathe = Math.sin(Date.now() * 0.002 + data.lng) * 0.1;
    meshRef.current.scale.y = THREE.MathUtils.lerp(meshRef.current.scale.y, height + breathe, 0.05);
    meshRef.current.position.y = meshRef.current.scale.y / 2;
  });

  return (
    <mesh ref={meshRef} position={[pos.x, 0, pos.z]}>
      <cylinderGeometry args={[0.6, 0.6, 1, 6]} />
      <meshStandardMaterial 
        ref={materialRef}
        color={color}
        emissive={color}
        emissiveIntensity={2}
        roughness={0.2}
      />
    </mesh>
  );
};

// ==========================================
// 主应用场景
// ==========================================
export default function App() {
  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      {/* 科技感装饰UI */}
      <div style={{ position: 'absolute', top: 30, left: 30, color: '#00ffff', fontFamily: 'monospace', zIndex: 10 }}>
        <h1 style={{ margin: 0, textShadow: '0 0 10px #00ffff', fontSize: '3rem' }}>GLOBAL LIFE EXPECTANCY</h1>
        <p style={{ margin: 0, opacity: 0.7 }}>SYS.VER: 2023.1 // SCANNING...</p>
      </div>

      <Canvas camera={{ position: [0, 90, 0], fov: 50 }}>
        <color attach="background" args={['#000000']} />
        <ambientLight intensity={0.2} />
        
        {/* 海洋、地图、扫描线、数据 */}
        <DigitalOcean />
        <HolographicMap />
        <ScannerLine />
        
        <group>
          {mockData.map((d) => (
            <DataSpike key={d.id} data={d} />
          ))}
        </group>

        {/* 鼠标控制：非常重要！用于你在这个页面用鼠标拖动、缩放，以对齐你的实体地图 */}
        <OrbitControls enableRotate={false} /> 

        {/* 电影级后期特效：辉光 + 暗角 */}
        <EffectComposer>
          <Bloom luminanceThreshold={0.2} luminanceSmoothing={0.9} intensity={1.5} />
          <Vignette eskil={false} offset={0.1} darkness={1.1} />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 跑起来后，你如何配合你的物理地图？（极其关键的一步！）

既然你的物理地图是**纯白色**且有**0.3cm凸起**，当你在黑暗的房间里把这个网页全屏投射上去时，你会发现奇迹：

1. **暗蓝色网格海洋**：投影仪会将带有流动网格的水纹投射在最低平的“海洋”部分，因为底色是白色，这个幽蓝色的水波会显得非常清澈。
2. **高亮全息国界线**：代码中会自动绘制发着青色荧光（`#00ffff`）的国界线。由于你的大陆凸起了 0.3cm，**当全息边界线刚好投射在物理凸起的边缘时，会产生完美的裸眼 3D 错觉！** 大陆仿佛一块悬浮的发光电路板。
3. **雷达扫描线**：那道透明的高亮光柱会在你的物理地图上左右扫荡，因为有实体凸起，光柱扫过 0.3cm 的台阶时会发生物理折射，那绝对是好莱坞级别的科幻感。

### 操作对齐指南：
当你把投影仪打开并全屏浏览器后，你会发现数字地图跟你的物理雕刻地图**不重合**。
这时候，你可以**使用鼠标**：
* **按住鼠标右键拖动**：可以平移整个数字地图。
* **滚动鼠标滚轮**：可以放大缩小整个数字地图。
利用这两个操作，仔细将屏幕上发着青光的国界线，**严丝合缝地对齐**到你实体地图大陆凸起的边缘。一旦对齐，千万别动鼠标，直接开始录制或播放你的数据动画！

把这段发给 TRAE，跑起来看看效果，绝对会让你的展示成为全场焦点！如果运行成功，我们下一步可以把年份的时间轴加回去。
