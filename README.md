# Clinical Formulation Diagnostic: Physics-Based Disintegration Time (DT) Estimator

A browser-based, physics-driven pre-formulation diagnostic tool designed for pharmaceutical R&D scientists, academic researchers, and formulation consultants. Built as a zero-dependency, single-file web application (`index.html`), it predicts **in vitro disintegration time (DT)** across **Uncoated Compressed Tablets**, **Coated Tablets**, and **Hard Capsules** using dimension-sensitive physical equations paired with an empirical calibration loop (`C_cal`) targeting **±5% bench accuracy**.

---

## Key Features

- **Clinical Diagnostic Workflow:** Organizes inputs into targeted diagnostic panels by dosage form—asking only for the physical parameters relevant to the selected presentation.
- **Dimension-Sensitive Physics Engine:** Links tablet geometry (`D`, `h`), breaking force (`F`), porosity (`ε`), effective pore radius (`r`), apparent contact angle (`θ`), swelling ratio (`S_v`), and test medium fluid properties (`γ`, `μ` at 37 °C) directly into sequential stage calculations.
- **Three Common Dosage Presentations:**
  - **Uncoated Compressed Tablets:** Computes tensile strength (`σ_t`), capillary wicking time (`t_wick`), and matrix rupture/erosion time (`t_rupture`).
  - **Coated Tablets:** Adds coating barrier lag (`t_lag`) based on coat type (immediate film, enteric, sugar), coat weight gain (`% w/w`), thickness (`µm`), and dissolution/rupture rate (`µm/s`).
  - **Hard Capsules:** Models gelatin and HPMC shell hydration/rupture lag (`t_lag`) across standard capsule sizes (`00` through `4`) alongside powder/granule plug dispersion.
- **±5% Bench Calibration Loop (`C_cal`):** Enter an actual observed lab DT to inspect `% Error` immediately and update the batch-family calibration factor (`C_cal = Actual DT / Raw DT`) with one click.
- **Session Trial Logger & CSV Export:** Log multiple formulation candidates side-by-side and export results to `dt-formulation-trials.csv`.
- **Offline & Mobile-Ready:** Runs 100% client-side with zero external libraries, servers, or API keys—ideal for GitHub Pages hosting and live exhibition/workshop QR demos.

---

## Scientific & Mathematical Model

Total predicted disintegration time is modeled as a sum of sequential physical stages scaled by a batch-family calibration factor `C_cal`:

$$DT_{\text{pred}} = C_{\text{cal}} \times \left(t_{\text{lag}} + t_{\text{wick}} + t_{\text{rupture}}\right)$$

### 1. Mechanical Tensile Strength (`σ_t`)
Converts breaking force (`F`, in Newtons) and cylindrical tablet geometry (`D`, `h`) into structural bond resistance:

$$\sigma_t = \frac{2F}{\pi D h}$$

### 2. Outer Coating or Shell Barrier Lag (`t_lag`)
- **Uncoated Tablet:** `t_lag = 0`
- **Coated Tablet:** Derived from coat thickness, dissolution/rupture rate, coat weight gain (`%`), and polymer class factor.
- **Hard Capsule:** Derived from shell wall thickness (`µm`), polymer hydration rate (Gelatin vs. HPMC), and medium viscosity ratio.

### 3. Capillary Wicking & Penetration Time (`t_wick`)
Based on Washburn capillary penetration across the effective half-thickness path (`L_eff = h / 2`) through a tortuous pore network (`τ = 1 / √ε`):

$$t_{\text{wick}} \propto \frac{\tau^2 \cdot L_{\text{eff}}^2 \cdot \mu}{r \cdot \gamma \cdot \max(\cos\theta,\, \cos\theta_{\min})}$$

### 4. Matrix Rupture & Erosion Time (`t_rupture`)
Balances inter-particle bond strength (`σ_t`) and viscous resistance (`μ`) against internal swelling expansion (`S_v - 1`), porosity (`ε`), and surface tension (`γ`):

$$t_{\text{rupture}} \propto \frac{\sigma_t \cdot \mu^{0.5}}{\varepsilon^{0.5} \cdot (S_v - 1)^{0.5} \cdot \gamma^{0.5}}$$

---

## Quick Start & GitHub Pages Deployment

1. Save `index.html` and `README.md` in the root folder of your GitHub repository.
2. Open your repository **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch** (`main` / `/root`) and click **Save**.
4. Access your live calculator at `https://<your-username>.github.io/<repository-name>/`.

---

## Live Workshop & Exhibition Demo Flow

1. **Baseline Run (Uncoated Tablet):** Load reference values (e.g., `8.0 kp`, `8.0 mm` diameter, `4.0 mm` thickness) and press **Calculate DT** to inspect `σ_t`, `t_wick`, and `t_rupture`.
2. **Dimension Sensitivity Check:** Increase thickness (`4.0 → 5.0 mm`) or hardness (`8.0 → 10.0 kp`) and re-calculate to demonstrate real-time physical shifts.
3. **Dosage Mode Switch:** Switch to **Coated Tablet** or **Hard Capsule** to compare barrier lag effects.
4. **Bench Calibration & CSV Export:** Enter an observed lab DT, apply the suggested `C_cal` to bring error inside `±5%`, save multiple trials, and click **Export CSV**.

---

## Intended Use & Disclaimer

This tool is designed as a **pre-formulation decision-support and educational modeling aid** to narrow experimental design spaces and reduce bench screening iterations. Final compendial compliance must always be verified using validated pharmacopeial disintegration apparatus testing.
