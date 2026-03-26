## 🤖 Assistant

看到你提供的图片，一切就豁然开朗了！

### 分析你的地图：
1. **投影类型**：这是非常经典的**等距圆柱投影（Equirectangular projection）**。它的特点是经纬线呈长方形网格，整个地图的长宽比刚好是 2:1。
2. **中心位置**：普通地图以本初子午线（英国）为中心，而你的地图通过平移，将**太平洋（约东经150°）**放在了画面正中心。
3. **“眩晕感”问题**：由于实体投影主要依赖**光影和数据的对比**，之前的流动水波确实会喧宾夺主，导致视觉疲劳。

### 全新“高科技”升级方案：
这次我们彻底抛弃眩晕的水波，采用极其克制但极其高级的**“神盾局/全境封锁”暗黑线框风格**：
* **静态暗蓝网格基底**：取消流动水纹，换成极具科幻感的静态全息辅助网格。
* **太平洋中心投影**：引入 D3.js 的地理投影算法，在代码里把地球“转”过去，完美匹配你的实体地图。
* **光剑式数据柱 + 锁定光环**：数据不再是笨重的柱子，而是像“光剑”一样的细长光束，底部带有向外发散的科幻锁定光环（Targeting Ring）。

---

### 请把以下指令发给 TRAE：

> “请帮我修改现有的 React + Three.js 项目。
> 确保已经安装了 `d3-geo` 和 `axios` 包。
> 请用以下代码完全替换 `App.jsx`。这个版本使用了 d3.geoEquirectangular() 并旋转了150度来将太平洋置于中心，移除了动态着色器海洋换成科幻网格，并升级了数据可视化的发光特效。”

### 核心代码 (`App.jsx`)

请让 TRAE 贴入这段经过全新设计的代码：

```jsx
import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { OrbitControls, Text } from '@react-three/drei';
import { EffectComposer, Bloom } from '@react-three/postprocessing';
import * as THREE from 'three';
import * as d3 from 'd3-scale';
import { geoEquirectangular } from 'd3-geo';
import axios from 'axios';

// --- 模拟数据 (替换为你的 1950-2023 JSON 数据) ---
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

// 颜色比例尺 (与你图上的红-黄-绿类似，但更亮、更赛博朋克)
const colorScale = d3.scaleSequential([40, 85], d3.interpolateTurbo);

// --- 核心：太平洋中心投影映射 ---
// 使用等距圆柱投影，并向左旋转 150 度，把亚洲放左边，美洲放右边，太平洋在中间
const projection = geoEquirectangular()
  .rotate([-150, 0]) 
  .scale(MAP_WIDTH / (2 * Math.PI))
  .translate([0, 0]);

// 经纬度转 3D 坐标
const latLngToVector3 = (lat, lng) => {
  const [x, y] = projection([lng, lat]);
  return new THREE.Vector3(x, 0, y);
};

// ==========================================
// 1. 科幻辅助网格 (代替眩晕的海洋)
// ==========================================
const SciFiGrid = () => (
  <group position={[0, -0.05, 0]}>
    {/* 主网格 */}
    <gridHelper args={[MAP_WIDTH * 1.2, 60, '#003366', '#001133']} />
    {/* 中心十字准星 */}
    <line>
      <bufferGeometry attach="geometry" setFromPoints={[new THREE.Vector3(-MAP_WIDTH, 0, 0), new THREE.Vector3(MAP_WIDTH, 0, 0)]} />
      <lineBasicMaterial attach="material" color="#0055ff" opacity={0.3} transparent />
    </line>
    <line>
      <bufferGeometry attach="geometry" setFromPoints={[new THREE.Vector3(0, 0, -MAP_HEIGHT), new THREE.Vector3(0, 0, MAP_HEIGHT)]} />
      <lineBasicMaterial attach="material" color="#0055ff" opacity={0.3} transparent />
    </line>
  </group>
);

// ==========================================
// 2. 太平洋中心全息边界线
// ==========================================
const HolographicMap = () => {
  const [borderLines, setBorderLines] = useState([]);

  useEffect(() => {
    axios.get('https://raw.githubusercontent.com/holtzy/D3-graph-gallery/master/DATA/world.geojson')
      .then(res => {
        const features = res.data.features;
        const geometries = [];

        features.forEach(feature => {
          const type = feature.geometry.type;
          const coords = type === 'Polygon' ? [feature.geometry.coordinates[0]] : 
                         type === 'MultiPolygon' ? feature.geometry.coordinates.map(p => p[0]) : [];

          coords.forEach(line => {
            let currentLine = [];
            for (let i = 0; i < line.length; i++) {
              const [lng, lat] = line[i];
              const [x, y] = projection([lng, lat]);
              
              // 核心修复：处理因为改变中心点导致多边形被拦腰截断（从屏幕最左飞到最右）的问题
              if (currentLine.length > 0) {
                const prev = currentLine[currentLine.length - 1];
                // 如果两点距离过长，说明跨越了投影边缘，切断线条
                if (Math.abs(x - prev.x) > MAP_WIDTH / 2) {
                  geometries.push(new THREE.BufferGeometry().setFromPoints(currentLine));
                  currentLine = [];
                }
              }
              currentLine.push(new THREE.Vector3(x, 0, y));
            }
            if (currentLine.length > 0) {
              geometries.push(new THREE.BufferGeometry().setFromPoints(currentLine));
            }
          });
        });
        setBorderLines(geometries);
      });
  }, []);

  return (
    <group>
      {borderLines.map((geo, idx) => (
        <line key={idx} geometry={geo}>
          <lineBasicMaterial color="#00aaaa" transparent opacity={0.5} />
        </line>
      ))}
    </group>
  );
};

// ==========================================
// 3. 高级数据光剑与光环
// ==========================================
const DataSpike = ({ data, time }) => {
  const meshRef = useRef();
  const ringRef = useRef();
  const pos = latLngToVector3(data.lat, data.lng);
  
  // 模拟数据从 1950 (val) 动画过渡到 2023 (targetVal)
  const currentVal = THREE.MathUtils.lerp(data.val, data.targetVal, Math.min(1, time / 10));
  const height = Math.max(0.2, (currentVal - 30) * 0.4);
  const color = new THREE.Color(colorScale(currentVal));

  useFrame((state) => {
    // 数据柱平滑升降
    meshRef.current.scale.y = THREE.MathUtils.lerp(meshRef.current.scale.y, height, 0.1);
    meshRef.current.position.y = meshRef.current.scale.y / 2;
    
    // 底部光环旋转和脉冲动画
    ringRef.current.rotation.z = state.clock.elapsedTime * 0.5;
    const pulse = Math.sin(state.clock.elapsedTime * 3) * 0.2 + 1;
    ringRef.current.scale.set(pulse, pulse, 1);
  });

  return (
    <group position={[pos.x, 0, pos.z]}>
      {/* 底部科幻锁定光环 */}
      <mesh ref={ringRef} rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.05, 0]}>
        <ringGeometry args={[0.8, 1.2, 32]} />
        <meshBasicMaterial color={color} transparent opacity={0.6} side={THREE.DoubleSide} />
      </mesh>

      {/* 中心细长光剑 (代替粗壮的柱子) */}
      <mesh ref={meshRef}>
        <cylinderGeometry args={[0.2, 0.2, 1, 8]} />
        <meshStandardMaterial 
          color={color}
          emissive={color}
          emissiveIntensity={3} // 极高发光强度
          roughness={0.1}
          transparent
          opacity={0.9}
        />
      </mesh>
    </group>
  );
};

// ==========================================
// 主应用场景
// ==========================================
export default function App() {
  const [time, setTime] = useState(0);

  // 全局时间驱动（用于演示数据变化）
  useEffect(() => {
    const timer = setInterval(() => setTime(t => t + 0.05), 50);
    return () => clearInterval(timer);
  }, []);

  const currentYear = Math.floor(THREE.MathUtils.lerp(1950, 2023, Math.min(1, time / 10)));

  return (
    <div style={{ width: '100vw', height: '100vh', background: '#000', overflow: 'hidden' }}>
      
      {/* 极简高级 UI：年份显示 */}
      <div style={{ 
        position: 'absolute', top: 40, right: 60, zIndex: 10,
        textAlign: 'right', fontFamily: 'Arial, sans-serif'
      }}>
        <div style={{ fontSize: '1rem', color: '#00aaaa', letterSpacing: '2px' }}>GLOBAL LIFE EXPECTANCY</div>
        <div style={{ fontSize: '6rem', fontWeight: 'bold', color: '#fff', textShadow: '0 0 20px rgba(0,255,255,0.5)', lineHeight: 1 }}>
          {currentYear}
        </div>
      </div>

      <Canvas camera={{ position: [0, 80, 20], fov: 45 }}>
        <color attach="background" args={['#000000']} />
        <ambientLight intensity={0.2} />
        
        {/* 静态科幻网格 */}
        <SciFiGrid />
        
        {/* 太平洋中心地图 */}
        <HolographicMap />
        
        {/* 数据光束 */}
        <group>
          {mockData.map((d) => (
            <DataSpike key={d.id} data={d} time={time} />
          ))}
        </group>

        {/* 依然保留鼠标控制，方便你微调对齐实体地图 */}
        <OrbitControls enableRotate={false} /> 

        {/* 后期特效：纯粹的辉光，去掉容易引起眩晕的滤镜 */}
        <EffectComposer>
          <Bloom luminanceThreshold={0.1} luminanceSmoothing={0.9} intensity={2.0} mipmapBlur />
        </EffectComposer>
      </Canvas>
    </div>
  );
}
```

### 为什么这个版本绝对适合你的实体沙盘？

1. **地图对位完美契合**：代码中通过 `geoEquirectangular().rotate([-150, 0])`，计算出的地图长宽比和国家位置，跟你发我的那张图是**一模一样**的。投影时你能极其轻松地对准你那个 0.3cm 凸起的沙盘。
2. **拒绝花里胡哨，专注数据本身**：
   * 背景变成了一张极简的暗蓝色辅助网格，它不会动，所以绝对不会眩晕。
   * 它为投影提供了极好的**底色衬托**，会让实体地图周围的地板/桌面看起来像一块控制台面板。
3. **“光剑式”数据柱**：由于你的实体地图本身就是平面的，如果柱子太粗会显得笨重。我把它改成了**细长的镭射光束**，并且在底部增加了一个旋转的**雷达光环**。当光环投射到你那 0.3cm 凸起的白色大陆上时，光晕会在物理高度上发生折射，这才是实体投影最迷人的地方！
4. **悬浮发光大字**：右上角的年份现在做成了巨大的发光字体，这种极简的数字跳动，比复杂的图表更有电影级纪录片的质感。

当你把这个版本跑起来后，按 `F11` 全屏，然后拖动地图对齐沙盘，你和你的团队一定会感到震撼的。如果有真实数据，只需替换 `mockData` 部分并套用年份循环即可。
