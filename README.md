# BMI Calculator (Flutter App)

## 📱 Overview
A simple and user-friendly **BMI Calculator App** built with **Flutter** — created for Module 17 assignment.

---

## ✨ Features
✅ Weight input with unit toggle (**kg / lb**)  
✅ Height input with unit toggle (**cm / m / ft + in**)  
✅ Decimal input supported  
✅ Auto-carry when inch ≥ 12  
✅ Error handling with SnackBar  
✅ Color-coded result chip  
✅ Clean Material 3 UI

---

## 🧮 Formula
BMI = weight(kg) / height(m)^2  

| Category | BMI Range | Color |
|-----------|------------|--------|
| Underweight | < 18.5 | 🔵 Blue |
| Normal | 18.5–24.9 | 🟢 Green |
| Overweight | 25–29.9 | 🟠 Orange |
| Obese | ≥ 30 | 🔴 Red |

---

## 🧪 Example Tests
| Input | Expected BMI | Category |
|--------|----------------|-----------|
| 70 kg, 170 cm | ≈ 24.2 | Normal |
| 155 lb, 5′7″ | ≈ 24.3 | Normal |
| 95 kg, 165 cm | ≈ 34.9 | Obese |

---

## 🚀 Run Instructions
```bash
flutter create bmi_calculator
cd bmi_calculator
# replace lib/main.dart with provided code
flutter pub get
flutter run
