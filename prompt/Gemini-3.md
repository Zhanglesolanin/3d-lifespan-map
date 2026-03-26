## 🤖 Assistant

这真是一个绝佳的升级方向！

要把**大陆和海洋填上不同的颜色**，同时还要**带有不眩晕的科幻动感**，并且**太平洋依然居中**，如果只用之前的线框是做不到的。

作为资深前端，我为你引入一种在投影映射领域非常高级的技巧：**“离屏 Canvas 遮罩着色器（Off-screen Canvas Mask Shader）”**。
我们会让代码在后台瞬间画一张精准的黑白世界地图（以太平洋为中心），然后把它当做“遮罩”传给 3D 显卡（WebGL）。这样，显卡就能精准区分哪里是大陆、哪里是海洋，并分别为它们注入**不同的呼吸流光动态颜色**！

同时，我也会使用 `@react-three/drei` 的 3D 文字组件，在每个光剑旁边加上平躺在地图上的**悬浮数字标签**。

---

### 请把以下指令发给 TRAE：

> “请帮我修改现有的 React + Three.js 项目。
> 请确保已经安装了 `three`, `@react-three/fiber`, `@react-three/drei`, `@react-three/postprocessing`, `d3-geo`, `d3-scale`, `axios`。
> 请用以下代码完全替换 `App.jsx`。这个版本采用了离屏 Canvas 生成大陆遮罩，使用了自定义 Shader 来渲染动态的大陆和海洋颜色，并在数据柱旁边增加了悬浮的 3D 文字标签。”

### 核心代码 (`App.jsx`)

直接复制以下代码给 TRAE：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Text } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
import { geoEquirectangular, geoPath } from 'd3-geo';
import axios from 'axios';

// --- 模拟数据 (带上了国家名字缩写) ---
const mockData = [
  { id: 'CN', name: 'China', lng: 104.1954, lat: 35.8617, val: 43.8, targetVal: 78.2 },
  { id: 'US', name: 'USA', lng: -95.7129, lat: 37.0902, val: 68.1, targetVal: 79.1 },
  { id: 'IN', name: 'India', lng: 78.9629, lat: 20.5937, val: 41.2, targetVal: 70.8 },
  { id: 'RU', name: 'Russia', lng: 105.3188, lat: 61.5240, val: 55.5, targetVal: 72.8 },
  { id: 'BR', name: 'Brazil', lng: -51.9253, lat: -14.2350, val: 48.5, targetVal: 75.5 },
  { id: 'ZA', name: 'South Africa', lng: 22.9375, lat: -30.5595, val: 43.1, targetVal: 64.3 },
  { id: 'AU', name: 'Australia', lng: 133.7751, lat: -25.2744, val: 69.0, targetVal: 83.2 }
];

// --- 核心配置 ---
const MAP_WIDTH = 200; 
const MAP_HEIGHT = 100;

// 太平洋居中投影 (用于计算数据的 3D 坐标)
const projection = geoEquirectangular()
  .rotate([-150, 0]) 
  .scale(MAP_WIDTH / (2 * Math.PI))
  .translate([MAP_WIDTH / 2, MAP_HEIGHT / 2]);

// 经纬度转 3D 坐标 (映射到 WebGL 的平面)
const latLngToVector3 = (lat, lng) => {
  const [x, y] = projection([lng, lat]);
  return new THREE.Vector3(x - MAP_WIDTH / 2, 0, y - MAP_HEIGHT / 2);
};

// 颜色比例尺
const colorScale = d3.scaleSequential([40, 85], d3.interpolateTurbo);

// ==========================================
// 1. 动态智能地图材质 (核心：大陆与海洋分离着色)
// ==========================================
const SmartMapSurface = () => {
  const [mapTex, setMapTex] = useState(null);
  const materialRef = useRef();

  // 离屏 Canvas 绘制遮罩
  useEffect(() => {
    axios.get('https://raw.githubusercontent.com/holtzy/D3-graph-gallery/master/DATA/world.geojson')
      .then(res => {
        const canvas = document.createElement('canvas');
        const W = 2048; const H = 1024;
        canvas.width = W; canvas.height = H;
        const ctx = canvas.getContext('2d');

        // 配置 Canvas 的投影（必须与数据投影完全一致）
        const canvasProj = geoEquirectangular()
          .rotate([-150, 0])
          .scale(W / (2 * Math.PI))
          .translate([W / 2, H / 2]);
        const path = geoPath(canvasProj, ctx);

        // 背景全黑 (代表海洋)
        ctx.fillStyle = '#000000';
        ctx.fillRect(0, 0, W, H);

        // 大陆画纯白 (代表遮罩中的高亮区域)
        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        path(res.data);
        ctx.fill();

        const texture = new THREE.CanvasTexture(canvas);
        texture.minFilter = THREE.LinearFilter;
        setMapTex(texture);
      });
  }, []);

  // 将时间传给 Shader 产生动感
  useFrame((state) => {
    if (materialRef.current) {
      materialRef.current.uniforms.uTime.value = state.clock.elapsedTime;
    }
  });

  const shaderArgs = useMemo(() => ({
    uniforms: {
      uMapTex: { value: null },
      uTime: { value: 0 }
    },
    vertexShader: `
      varying vec2 vUv;
      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `,
    // 核心动感着色器
    fragmentShader: `
      uniform sampler2D uMapTex;
      uniform float uTime;
      varying vec2 vUv;

      void main() {
        // 读取遮罩：1.0 是大陆，0.0 是海洋
        float isLand = texture2D(uMapTex, vUv).r;

        // --- 海洋特效 (深邃静谧，带有极微弱的脉冲网格，不眩晕) ---
        vec2 grid = fract(vUv * 50.0);
        float gridLine = step(0.98, grid.x) + step(0.98, grid.y);
        vec3 oceanColor = vec3(0.0, 0.02, 0.08); // 极深的夜空蓝
        oceanColor += gridLine * vec3(0.0, 0.1, 0.2) * (sin(uTime) * 0.3 + 0.7);

        // --- 大陆特效 (赛博青色，带有从左到右的扫描流光) ---
        vec3 landBaseColor = vec3(0.0, 0.15, 0.2); // 大陆底色
        float scanline = smoothstep(0.8, 1.0, sin(vUv.x * 30.0 - uTime * 1.5)); // 扫描光带
        vec3 landHighlight = vec3(0.0, 0.6, 0.6); // 扫描高亮颜色
        vec3 landColor = mix(landBaseColor, landHighlight, scanline * 0.5);

        // 最终混合
        vec3 finalColor = mix(oceanColor, landColor, isLand);
        gl_FragColor = vec4(finalColor, 1.0);
      }
    `
  }), []);

  // 等待纹理加载完成后再将其传入 shader
  useEffect(() => {
    if (mapTex && materialRef.current) {
      materialRef.current.uniforms.uMapTex.value = mapTex;
    }
  }, [mapTex]);

  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, -0.01, 0]}>
      <planeGeometry args={[MAP_WIDTH, MAP_HEIGHT]} />
      {mapTex ? (
        <shaderMaterial ref={materialRef} args={[shaderArgs]} transparent />
      ) : (
        <meshBasicMaterial color="#000" />
      )}
    </mesh>
  );
};

// ==========================================
// 2. 数据光剑与悬浮数字标签
// ==========================================
const DataSpike = ({ data, time }) => {
  const meshRef = useRef();
  const ringRef = useRef();
  const pos = latLngToVector3(data.lat, data.lng);
  
  // 模拟数据从起点平滑过渡到终点
  const currentVal = THREE.MathUtils.lerp(data.val, data.targetVal, Math.min(1, time / 10));
  const height = Math.max(0.2, (currentVal - 30) * 0.4);
  const color = new THREE.Color(colorScale(currentVal));

  useFrame((state) => {
    meshRef.current.scale.y = THREE.MathUtils.lerp(meshRef.current.scale.y, height, 0.1);
    meshRef.current.position.y = meshRef.current.scale.y / 2;
    ringRef.current.rotation.z = state.clock.elapsedTime * 0.5;
  });

  return (
    <group position={[pos.x, 0, pos.z]}>
      {/* 底部雷达光环 */}
      <mesh ref={ringRef} rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.05, 0]}>
        <ringGeometry args={[0.8, 1.2, 32]} />
        <meshBasicMaterial color={color} transparent opacity={0.6} side={THREE.DoubleSide} />
      </mesh>

      {/* 镭射光剑 */}
      <mesh ref={meshRef}>
        <cylinderGeometry args={[0.2, 0.2, 1, 8]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={3} roughness={0.1} />
      </mesh>

      {/* 悬浮数字标签 (平躺在地图上) */}
      <Text
        position={[1.5, 0.1, 0]} // 在柱子右侧偏下一点
        rotation={[-Math.PI / 2, 0, 0]} // 平躺，使得投影可以直接打在实体大陆上
        fontSize={1.2}
        color={color}
        anchorX="left"
        anchorY="middle"
        font="https://fonts.gstatic.com/s/roboto/v20/KFOmCnqEu92Fr1Mu4mxM.woff" // 默认科技英文字体
        outlineWidth={0.05}
        outlineColor="#000000" // 黑色描边能让字在复杂背景下更清晰
      >
        {currentVal.toFixed(1)} YRS
      </Text>
    </group>
  );
};

// ==========================================
// 主应用场景
// ==========================================
export default function App() {
  const [time, setTime] = useState(0);

  // 驱动时间轴
  useEffect(() => {
    const timer = setInterval(() => setTime(t => t + 0.05), 50);
    return () => clearInterval(timer);
  }, []);

  const currentYear = Math.floor(THREE.MathUtils.lerp(1950, 2023, Math.min(1, time / 10)));

  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      
      {/* 年份大屏 UI */}
      <div style={{ 
        position: 'absolute', top: 40, right: 60, zIndex: 10,
        textAlign: 'right', fontFamily: 'Arial, sans-serif'
      }}>
        <div style={{ fontSize: '1.2rem', color: '#00aaaa', letterSpacing: '3px' }}>LIFE EXPECTANCY</div>
        <div style={{ fontSize: '7rem', fontWeight: 'bold', color: '#fff', textShadow: '0 0 20px #00ffff', lineHeight: 1 }}>
          {currentYear}
        </div>
      </div>

      <Canvas camera={{ position: [0, 80, 20], fov: 45 }}>
        <color attach="background" args={['#000000']} />
        <ambientLight intensity={0.5} />
        
        {/* 动态智能地图 */}
        <SmartMapSurface />
        
        {/* 遍历数据光束和数字 */}
        <group>
          {mockData.map((d) => (
            <DataSpike key={d.id} data={d} time={time} />
          ))}
        </group>

        {/* 鼠标调整视角，用于完美对齐投影台 */}
        <OrbitControls enableRotate={false} /> 

        {/* 电影级辉光 */}
        <EffectComposer>
          <Bloom luminanceThreshold={0.2} luminanceSmoothing={0.9} intensity={1.5} mipmapBlur />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 这个版本有哪些“肉眼可见”的升级：

1. **极其聪明的大陆着色（Smart Map Surface）**：
   * 我们不再依赖死板的国界线条。代码会在零点几秒内，在内存里偷偷画一张以太平洋为中心的黑白“遮罩面具”。
   * **海洋**：变成了极深的夜空蓝，带有一丝极其微弱的、不伤眼的脉冲网格。
   * **大陆**：变成了深邃的“赛博青色”，并且**有一种从左向右的柔和雷达扫描光带**。
   * **为什么这个对你特别重要？** 因为你的实体地图大陆凸起了 `0.3cm`！当这道柔和的扫描光带（Shader 里的 `scanline`）划过你的实体地图时，光线会在 `0.3cm` 的边缘发生**真实的物理折射和阴影**。你会看到光芒真的是“爬”过了大陆的悬崖，这个效果是纯平屏幕绝对做不出来的！

2. **自带描边的悬浮数字（Floating Text）**：
   * 在每根光剑旁边，新增了随数据实时跳动的数字（比如 `78.2 YRS`）。
   * 我特意设置了 `rotation={[-Math.PI / 2, 0, 0]}` 让文字**平躺在地图上**。这样当投影仪从上方往下打光时，文字会像印在你的白色台面上一样清晰。
   * 加了一层非常细微的黑色描边（`outlineColor="#000000"`），确保文字即使扫过亮色的光带，也依然锐利可读。

3. **彻底解决眩晕感**：
   * 所有的动态效果我用了 `smoothstep` 和非常缓慢的 `sin` 函数（如 `uTime * 1.5`）。它现在的感觉更像是科幻电影里静谧、高级的军方战略指挥台，而不是花里胡哨的游戏大厅。

让 TRAE 跑起来，按 F11 全屏投到你的沙盘上看看效果！如果有任何颜色（比如想把大陆改成幽绿色，或者把海洋彻底变成黑色不发光）需要微调，你只需在代码的 `fragmentShader` 里面改一下色号就可以了，极其方便！
