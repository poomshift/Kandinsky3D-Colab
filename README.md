<img src="./assets/banner.jpg" alt="Kandinsky3D Banner" width="420">

# 🎨 Kandinsky3D Google Colab + Gradio UI

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/poomshift/Kandinsky3D-Colab/blob/main/Kandinsky3D_Colab_UI.ipynb)

Google Colab notebook with a **Gradio Web UI** for [**ai-forever/Kandinsky3D**](https://github.com/ai-forever/Kandinsky3D) — generate high-detail 3D meshes (`.glb`) and PBR textures (Albedo + Metallic/Roughness) from a single image.

---

## ✨ Features / ฟีเจอร์หลัก
- **🖼️ Image → 3D (Geometry + PBR Texture):** อัปโหลดภาพ RGB หรือ PNG พื้นหลังโปร่งใส → ลบพื้นหลังอัตโนมัติ (RMBG-2.0) → สร้างโมเดล 3D `.glb` → สร้างพื้นผิว PBR พร้อมหมุนดู 3D ในหน้าเว็บและดาวน์โหลดได้ทันที
- **🎨 Texture Existing Mesh:** อัปโหลดภาพอ้างอิง + ไฟล์ 3D เดิม (`.glb`, `.gltf`, `.obj`, `.ply`) เพื่อสร้างพื้นผิว PBR ใหม่
- **🧠 Smart VRAM Management:** สลับโหลด/คืนหน่วยความจำระหว่าง Geometry กับ Texture อัตโนมัติ พร้อมตั้งค่า CPU Offload ที่เหมาะกับการ์ดจอ (ใช้งานได้ตั้งแต่ **L4 22.5 GB** ขึ้นไป)
- **💾 Google Drive Support:** ตัวเลือกเชื่อม Google Drive เพื่อบันทึกไฟล์ผลลัพธ์ `.glb` และ Texture maps อัตโนมัติ

---

## ⚠️ Requirements / ข้อกำหนดก่อนใช้งาน

1. **GPU Runtime (SM 8.0+):**
   - Go to `Runtime` → `Change runtime type` → select **L4 (22.5 GB)**, **A100 (40/80 GB)**, or **H100**.
   - ❌ **T4 is NOT supported** because Kandinsky3D's CUDA kernels require Compute Capability **SM 8.0 or newer** (T4 is SM 7.5).
2. **Hugging Face Token (Gated Models):**
   - Request access (Agree & Access) on Hugging Face before running:
     - **Required:** [facebook/dinov3-vith16plus-pretrain-lvd1689m](https://huggingface.co/facebook/dinov3-vith16plus-pretrain-lvd1689m)
     - **Optional (for auto background removal):** [briaai/RMBG-2.0](https://huggingface.co/briaai/RMBG-2.0)
   - Create a Read token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) and paste it into Colab Secrets as `HF_TOKEN` (or enter it in Cell 3).

---

## 🚀 Quick Start / วิธีใช้งาน
1. คลิกปุ่ม **Open in Colab** ด้านบน
2. เปลี่ยน Runtime เป็น **L4**, **A100** หรือ **H100**
3. รัน **Cell 1 → Cell 2 → Cell 3 → Cell 4 → Cell 5** ตามลำดับ
4. เปิดลิงก์ `https://xxxx.gradio.live` ที่แสดงใน Cell 5 เพื่อใช้งานหน้า UI

---

## 🙏 Credits
- Upstream model & code: [ai-forever/Kandinsky3D](https://github.com/ai-forever/Kandinsky3D) (Apache-2.0 License)
- Weights: [ai-forever/Kandinsky3D-geo](https://huggingface.co/ai-forever/Kandinsky3D-geo) & [ai-forever/Kandinsky3D-tex](https://huggingface.co/ai-forever/Kandinsky3D-tex)
