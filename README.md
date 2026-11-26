# CSS Fluid Typography & clamp() Formula Engine

A lightweight, zero-dependency mathematical engine to calculate fluid responsive typography tokens without media queries using Euler slope-intercept linear interpolation ($y = mx + b$).

## ⚡ Live Online Calculator
Test and generate production CSS variables visually:
👉 **[Open Live CSS clamp() Calculator on DeepConverters](https://www.deepconverters.com/page/css-clamp-calculator)**

---

## 📐 Mathematical Model

$$\text{Slope } (m) = \frac{\text{MaxSize} - \text{MinSize}}{\text{MaxViewport} - \text{MinViewport}}$$

$$\text{Intercept } (b) = \text{MinSize} - (m \times \text{MinViewport})$$

$$\text{CSS Output} = \text{clamp}(\text{MinRem}, \text{SlopeVw} + \text{InterceptRem}, \text{MaxRem})$$

---

## 💻 Pure JavaScript Implementation

```javascript
function generateClamp(minPx, maxPx, minVw = 360, maxVw = 1200, rootSize = 16) {
  const minRem = (minPx / rootSize).toFixed(4);
  const maxRem = (maxPx / rootSize).toFixed(4);
  const slope = (maxPx - minPx) / (maxVw - minVw);
  const slopeVw = (slope * 100).toFixed(4);
  const interceptRem = ((minPx - (slope * minVw)) / rootSize).toFixed(4);
  const sign = interceptRem >= 0 ? '+' : '-';
  
  return `clamp(${minRem}rem, ${slopeVw}vw ${sign} ${Math.abs(interceptRem)}rem, ${maxRem}rem)`;
}

console.log(generateClamp(32, 64));
// Output: clamp(2.0000rem, 3.8095vw + 1.1429rem, 4.0000rem)
```

---

## 🔗 Related Engineering Solvers
- [PX to REM Converter](https://www.deepconverters.com/page/px-to-em-converter)
- [CSS Multi-Layer Box Shadow Studio](https://www.deepconverters.com/page/css-box-shadow-generator)
- [Beam Deflection Calculator](https://www.deepconverters.com/page/beam-deflection-calculator)

## Publisher & Project
Developed and Maintained by [DeepConverters](https://www.deepconverters.com)
