# 📦 CodePen Assets Repository

This repository is a dedicated host for assets (3D models, images, and scripts) used in my CodePen projects. 

## 🚀 How to use in CodePen
To bypass CORS issues and ensure fast delivery, use the **jsDelivr CDN** link instead of the raw GitHub link.

### URL Pattern:
`https://cdn.jsdelivr.net/gh/[username]/[repo]/[file-path]`

---

## 📁 Asset Directory

### 🧊 3D Models (.glb)
| Asset Name | CDN Link |
| :--- | :--- |
| **Example Model** | `https://cdn.jsdelivr.net/gh/YOUR_USERNAME/codepen-assets/models/example.glb` |

### 🖼️ Images & Textures
| Asset Name | CDN Link |
| :--- | :--- |
| **Placeholder** | `https://cdn.jsdelivr.net/gh/YOUR_USERNAME/codepen-assets/images/placeholder.jpg` |

### 📜 Scripts & CSS
| Asset Name | CDN Link |
| :--- | :--- |
| **Global Styles** | `https://cdn.jsdelivr.net/gh/YOUR_USERNAME/codepen-assets/css/style.css` |

---

## 🛠️ Optimization Checklist
- [ ] **Images:** Converted to `.webp` and resized to max 1920px.
- [ ] **3D Models:** Compressed via Draco (use `DRACOLoader` in Three.js).
- [ ] **File Size:** Keep individual files under 50MB (jsDelivr limit).

## 💡 Quick Tips
* **Refresh Cache:** If you update a file but CodePen shows the old version, add `@latest` after the repo name: `.../codepen-assets@latest/file.glb`.
* **CORS:** These links have CORS enabled by default, making them perfect for `<canvas>` and WebGL.