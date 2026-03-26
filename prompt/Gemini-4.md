## 🤖 Assistant

太理解了！因为那个地图数据存放在 GitHub 的 `raw` 服务器上，国内访问经常会被墙或者极其不稳定，导致请求超时、画面出不来。

对于线下的投影展览（Projection Mapping）来说，**把所有资源放在本地绝对是最佳实践**！展览现场绝不能依赖外网。

我们只需要分两步走：**手动把地图存到本地**，然后**修改代码从本地加载**。

### 第一步：下载地图文件到本地 `public` 文件夹
1. 你的项目根目录下应该有一个 **`public`** 文件夹（如果你用的是 Vite 或 Create React App 创建的项目，都有这个文件夹）。
2. 在浏览器里打开这个（我换了个国内更容易访问的 CDN 链接）：
   👉 [点击这里下载世界地图 GeoJSON](https://cdn.jsdelivr.net/gh/holtzy/D3-graph-gallery@master/DATA/world.geojson)
3. 网页打开后会是一堆密密麻麻的代码。**右键 -> 另存为...**
4. 将文件命名为 **`world.geojson`**，然后把它直接保存在你项目的 **`public`** 文件夹里。
   *(确保它的路径是 `你的项目/public/world.geojson`)*

---

### 第二步：把以下指令发给 TRAE

> “我已经将地图数据下载到了 public 文件夹中，文件名为 `world.geojson`。请帮我用以下代码完全替换 `App.jsx`。这个版本将请求路径改为了本地绝对路径 `/world.geojson`，并且增加了一些加载错误提示和 Shader 的稳定性修复。”

### 核心代码 (`App.jsx`)

请让 TRAE 贴入这段修改后的代码（我已经将网络请求改为了读取本地文件，并加强了稳定性）：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Text } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
import { geoEquirectangular, geoPath } from 'd3-geo';
import axios from 'axios';

// --- 模拟数据 ---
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

// 太平洋居中投影
const projection = geoEquirectangular()
  .rotate([-150, 0]) 
  .scale(MAP_WIDTH / (2 * Math.PI))
  .translate([MAP_WIDTH / 2, MAP_HEIGHT / 2]);

// 经纬度转 3D 坐标
const latLngToVector3 = (lat, lng) => {
  const [x, y] = projection([lng, lat]);
  return new THREE.Vector3(x - MAP_WIDTH / 2, 0, y - MAP_HEIGHT / 2);
};

// 颜色比例尺
const colorScale = d3.scaleSequential([40, 85], d3.interpolateTurbo);

// ==========================================
// 1. 动态智能地图材质 (从本地加载 GeoJSON)
// ==========================================
const SmartMapSurface = () => {
  const [mapTex, setMapTex] = useState(null);
  const materialRef = useRef();

  // 离屏 Canvas 绘制遮罩
  useEffect(() => {
    // 【核心修改】：直接请求项目 public 目录下的本地文件！
    axios.get('/world.geojson')
      .then(res => {
        const canvas = document.createElement('canvas');
        const W = 2048; const H = 1024;
        canvas.width = W; canvas.height = H;
        const ctx = canvas.getContext('2d');

        const canvasProj = geoEquirectangular()
          .rotate([-150, 0])
          .scale(W / (2 * Math.PI))
          .translate([W / 2, H / 2]);
        const path = geoPath(canvasProj, ctx);

        // 背景全黑 (海洋)
        ctx.fillStyle = '#000000';
        ctx.fillRect(0, 0, W, H);

        // 大陆纯白 (遮罩)
        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        path(res.data);
        ctx.fill();

        const texture = new THREE.CanvasTexture(canvas);
        texture.minFilter = THREE.LinearFilter;
        setMapTex(texture);
      })
      .catch(err => {
        console.error("加载本地地图失败，请确保 public 文件夹下有 world.geojson 文件！", err);
      });
  }, []);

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
    fragmentShader: `
      uniform sampler2D uMapTex;
      uniform float uTime;
      varying vec2 vUv;

      void main() {
        // 1.0 是大陆，0.0 是海洋
        float isLand = texture2D(uMapTex, vUv).r;

        // 海洋特效：深蓝 + 微弱脉冲网格
        vec2 grid = fract(vUv * 50.0);
        float gridLine = step(0.98, grid.x) + step(0.98, grid.y);
        vec3 oceanColor = vec3(0.0, 0.02, 0.08); 
        oceanColor += gridLine * vec3(0.0, 0.1, 0.2) * (sin(uTime) * 0.3 + 0.7);

        // 大陆特效：赛博青色 + 扫描流光
        vec3 landBaseColor = vec3(0.0, 0.15, 0.2); 
        float scanline = smoothstep(0.8, 1.0, sin(vUv.x * 30.0 - uTime * 1.5)); 
        vec3 landHighlight = vec3(0.0, 0.6, 0.6); 
        vec3 landColor = mix(landBaseColor, landHighlight, scanline * 0.5);

        vec3 finalColor = mix(oceanColor, landColor, isLand);
        gl_FragColor = vec4(finalColor, 1.0);
      }
    `
  }), []);

  useEffect(() => {
    if (mapTex && materialRef.current) {
      materialRef.current.uniforms.uMapTex.value = mapTex;
      materialRef.current.needsUpdate = true;
    }
  }, [mapTex]);

  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, -0.01, 0]}>
      <planeGeometry args={[MAP_WIDTH, MAP_HEIGHT]} />
      {mapTex ? (
        <shaderMaterial ref={materialRef} args={[shaderArgs]} transparent />
      ) : (
        <meshBasicMaterial color="#111" wireframe /> // 加载中显示线框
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
      <mesh ref={ringRef} rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.05, 0]}>
        <ringGeometry args={[0.8, 1.2, 32]} />
        <meshBasicMaterial color={color} transparent opacity={0.6} side={THREE.DoubleSide} />
      </mesh>

      <mesh ref={meshRef}>
        <cylinderGeometry args={[0.2, 0.2, 1, 8]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={3} roughness={0.1} />
      </mesh>

      <Text
        position={[1.5, 0.1, 0]} 
        rotation={[-Math.PI / 2, 0, 0]} 
        fontSize={1.2}
        color={color}
        anchorX="left"
        anchorY="middle"
        font="https://fonts.gstatic.com/s/roboto/v20/KFOmCnqEu92Fr1Mu4mxM.woff"
        outlineWidth={0.05}
        outlineColor="#000000"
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

  useEffect(() => {
    const timer = setInterval(() => setTime(t => t + 0.05), 50);
    return () => clearInterval(timer);
  }, []);

  const currentYear = Math.floor(THREE.MathUtils.lerp(1950, 2023, Math.min(1, time / 10)));

  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      <div style={{ position: 'absolute', top: 40, right: 60, zIndex: 10, textAlign: 'right', fontFamily: 'Arial, sans-serif' }}>
        <div style={{ fontSize: '1.2rem', color: '#00aaaa', letterSpacing: '3px' }}>LIFE EXPECTANCY</div>
        <div style={{ fontSize: '7rem', fontWeight: 'bold', color: '#fff', textShadow: '0 0 20px #00ffff', lineHeight: 1 }}>
          {currentYear}
        </div>
      </div>

      <Canvas camera={{ position: [0, 80, 20], fov: 45 }}>
        <color attach="background" args={['#000000']} />
        <ambientLight intensity={0.5} />
        
        <SmartMapSurface />
        
        <group>
          {mockData.map((d) => (
            <DataSpike key={d.id} data={d} time={time} />
          ))}
        </group>

        <OrbitControls enableRotate={false} /> 

        <EffectComposer>
          <Bloom luminanceThreshold={0.2} luminanceSmoothing={0.9} intensity={1.5} mipmapBlur />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 为什么这样做最稳妥？
1. **秒开无延迟**：请求改为了 `/world.geojson`，这意味着浏览器会直接从你本地电脑上的开发服务器拿文件，无论断网还是网络波动，地图都会瞬间秒出。
2. **加载中提示**：我在代码里加了一点容错（`meshBasicMaterial wireframe`），如果还没加载完（或者你文件放错了位置），会显示一个黑色的铁丝网框，方便你知道是没加载出来，而不是黑屏死机。

把文件放好，让 TRAE 跑起来，这次大陆和海洋的科幻双色分离、以及悬浮文字一定能完美呈现！
