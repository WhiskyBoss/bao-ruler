# 重子聲學振盪標準尺 BAO Standard Ruler

拖曳時代聲學視界 r_d 與 BAO 標準尺的互動計算，單一自包含 `index.html`，零外部相依。

## 功能
- **聲學視界積分**：r_d = ∫_{z_d}^∞ c_s(z)/H(z) dz，c_s = c/√[3(1+R)]、R = 3Ω_b/[4Ω_γ(1+z)]，H(z) 含輻射與 N_eff=3.046；以 u=ln(1+z) 代換數值積分。另給 r_s(z*=1090) 積分值。
- **兩種 r_d**：Eisenstein & Hu (1998) z_d 擬合式代入積分（已知 z_d≈1020 較 CAMB/CLASS ≈1060 偏低、r_d 偏高約 2.5%，頁面明確標示為近似），與 Aubourg et al. (2015) 校準擬合式（Planck 參數下 ≈146.9 Mpc，作為 BAO 標準尺）。
- **BAO 尺度**：任意觀測紅移的 D_M、D_A、D_H、D_V、Δθ=r_d/D_M、Δz=r_d H(z)/c，與 Planck 基準宇宙學對照表。
- **Alcock–Paczyński**：F_AP=D_M H/c = Δz/Δθ（r_d 消去）、α_⊥/α_∥/α_iso；模擬量測反推 D_M 與 H(z)，示範 r_d 誤估的影響方向。
- Δθ(z)、Δz(z) 曲線圖、四種宇宙學預設；`window.__app` 暴露核心函數供測試。

## 免責聲明
非營利教育用途，教學模型與近似：平坦 ΛCDM、固定 T_CMB=2.725 K、N_eff=3.046、Σm_ν=0.06 eV，未含非線性 BAO 位移、重構與紅移空間扭曲，數值僅供學習示意，不構成宇宙學參數推論結果。
