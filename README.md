# 冷凝器过冷度实验台

车用热泵舱侧冷凝器的交互式实验台。页面用准稳态三区模型计算 R134a 冷凝过程，左侧是三流程、18 根扁管的三维剖视，右侧是沿程温度、压焓图和充注扫描，可调节充注量、压缩机转速和进风，观察液柱如何占据换热面积，以及过冷度与系统能效的关系。

## 在线打开

https://xiyin-prog.github.io/condenser-subcooling-lab/

## 本地预览

在仓库根目录启动一个静态网页服务后再打开，例如：

```bash
python3 -m http.server 8080
```

然后访问 http://127.0.0.1:8080/ 。直接双击 `index.html` 有时会因浏览器对模块的限制而无法完整加载。

## 说明

这是单文件页面。Three.js r160 与 OrbitControls 已内嵌在 HTML 中（MIT License）；运行时会优先尝试 jsDelivr，失败则回退到内嵌副本。WebGL 不可用时会改为二维投影。制冷剂饱和焓和密度的拟合参考 [CoolProp HEOS，R134a，−40…95 °C](https://coolprop.org/fluid_properties/fluids/R134a.html)。
