<div align="center">

# 💧 Microplastic Detection in Drinking Water

**EIS and Edge AI: measure, analyse, detect**

<img src="< />
" alt="Concept illustration" width="800">

*Concept illustration only. Not a real setup or experimental result.*

</div>

---

## 📖 Project Overview
This academic project proposes a low-cost, on-site method to detect microplastics in drinking water using **Electrochemical Impedance Spectroscopy (EIS)** and **Edge AI** on an ESP32-S3.

Laboratory identification methods usually need costly instruments and skilled operators. This project studies whether a simpler method is feasible.

> **Status: Proposal stage.** No working prototype, source code or experimental results yet.

## ✨ Proposed Features
- ⚡ **Impedance measurement** of water samples over a frequency sweep
- 🧠 **On-device classification** without a cloud server
- 🌡️ **Control readings** of temperature and conductivity
- 💻 **Result display** on a laptop

## 🧩 Project Modules

| Module | Description |
|--------|-------------|
| Test Cell | Holds the water sample and two electrodes at fixed spacing |
| Impedance Module | AD5933 performs the frequency sweep |
| Processing Module | ESP32-S3 extracts impedance, phase, resistance and reactance |
| Detection Module | Trained model classifies the sample |
| Display Module | Shows the result on a laptop |

## 🛠️ Tech Stack (proposed)

| Layer | Technology |
|-------|------------|
| Sensing method | EIS |
| Impedance converter | AD5933 |
| Controller | ESP32-S3 |
| Communication | I2C |
| Intelligence | Edge AI classifier |

## 🔄 Detection Method

<div align="center">
<img src="<img width="979" height="567" alt="concept" src="https://github.com/user-attachments/assets/3fc9759d-ac7f-454f-8731-ca58ce839e1d" />
"<img width="979" height="567" alt="concept" src="https://github.com/user-attachments/assets/f4ae5864-4542-4f4c-af53-82cf1c277327" />
.png" 
</div>

## ⚠️ Challenges
- Dissolved salts and temperature can affect impedance more than microplastics do.
- Low-impedance samples may need an additional analog front-end circuit.

## 👥 Team

| Name | Register No. |
|---M.ravi kumar---|811224104069--------------|
|---p.kasiviswam---|811224104032--------------|
|---c.dharshini---|811224104032--------------|


| *Add name* | *Add number* |

## 🎓 Academic Advisory
**Guide:** *Add name*  
**Department and College:** *Add details*

## 📂 Documents
- [Detailed Methodology](docs/METHODOLOGY.md)
- [System Architecture](docs/SYSTEM_ARCHITECTURE.md)
- [Literature Review](docs/LITERATURE_REVIEW.md) (to be completed)
