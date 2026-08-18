<div align="center">

<img src="img/logo.png" alt="TrustX Logo" height="90" />

# ⚡ TrustX — UPI Payment Link Generator

**Generate instant, shareable UPI payment links in seconds.**
No app. No signup. No charges. Just share and get paid.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-TrustX-6C3AFA?style=for-the-badge)](https://github.com/D1L5H4N/TrustX)
[![Report Bug](https://img.shields.io/badge/🐛_Report_Bug-Issues-EF4444?style=for-the-badge)](https://github.com/D1L5H4N/TrustX/issues/new)
[![Request Feature](https://img.shields.io/badge/✨_Request_Feature-Ideas-F59E0B?style=for-the-badge)](https://github.com/D1L5H4N/TrustX/issues/new)

![TrustX Banner](img/trustx_preview.jpg)

</div>

---

## 🚀 What is TrustX?

**TrustX** is a lightweight Node.js-powered tool that lets anyone create a **shareable UPI payment link** in seconds. Just enter your UPI ID, name and an optional amount — TrustX generates a link and QR code that works with **every UPI app** in India.

> 💡 The best free alternative to payment gateways that charge **2–5% per transaction**. TrustX charges **zero**.

---

## 🧐 Features

| Feature | Details |
|---|---|
| 🌐 **Works Everywhere** | Browser-based, no app install needed |
| 🆓 **100% Free** | No hidden charges, ever |
| 🔐 **100% Secure** | No data stored on any server |
| 📷 **QR Code Support** | Scan & Pay with any UPI app |
| 💰 **Set Fixed Amount** | Pre-fill the payment amount |
| 📱 **All UPI Apps** | GPay, PhonePe, Paytm, BHIM & more |
| 🚫 **No Data Storage** | Links are generated client-side |
| ⚡ **Instant Links** | Ready to share in under 3 seconds |
| 💬 **WhatsApp Share** | One-click share via WhatsApp |
| 🎨 **Beautiful UI** | Dark glassmorphism design |

---

## 📸 Screenshots

> Open [http://localhost:8081/linkpe.html](http://localhost:8081/linkpe.html) after running locally to see the full UI.

---

## 🛠️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/D1L5H4N/TrustX.git
```

### 2. Navigate into the project folder

```bash
cd TrustX
```

### 3. Install dependencies

```bash
npm install
```

### 4. Run the app

```bash
npm start
```

### 🌟 That's it! Open your browser and go to:

```
http://localhost:8081/linkpe.html
```

---

## 🔗 Usage — API / Direct Link

You can directly generate a payment page by using query parameters in the URL:

```
http://localhost:8081/index.html?pa={UPI_ID}&pn={Name}&am={Amount}&cu=INR
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `pa` | ✅ Yes | UPI ID (e.g. `rahul@upi`) |
| `pn` | ❌ Optional | Payee name (e.g. `Rahul Sharma`) |
| `am` | ❌ Optional | Amount in INR (e.g. `500`) |
| `cu` | ❌ Optional | Currency (default: `INR`) |

**Example:**
```
http://localhost:8081/index.html?pa=rahul@upi&pn=Rahul&am=100&cu=INR
```

---

## 💻 Built With

| Technology | Purpose |
|---|---|
| ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) | Backend server |
| ![Express](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white) | Static file serving |
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) | Structure |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Glassmorphism UI |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Client-side logic |
| [QRious](https://github.com/neocotic/qrious) | QR code generation |

---

## 🍰 Contributing

Contributions are always welcome! Please follow these steps:

1. **Fork** this repository
2. **Create** a new branch (`git checkout -b feature/your-feature`)
3. **Commit** your changes (`git commit -m 'Add some feature'`)
4. **Push** to the branch (`git push origin feature/your-feature`)
5. **Open a Pull Request**

Please read [CONTRIBUTING.md](https://github.com/D1L5H4N/TrustX/blob/main/CONTRIBUTING.md) and our [CODE OF CONDUCT](https://github.com/D1L5H4N/TrustX/blob/main/CODE_OF_CONDUCT.md) before contributing.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](https://github.com/D1L5H4N/TrustX/blob/main/LICENSE) file for details.

---

## 🙏 Support

If you found TrustX helpful, please consider:

- ⭐ **Starring** this repository
- 🐛 **Reporting bugs** via [Issues](https://github.com/D1L5H4N/TrustX/issues)
- 💡 **Suggesting features** via [Issues](https://github.com/D1L5H4N/TrustX/issues)
- 📢 **Sharing** with friends and colleagues

---

<div align="center">

Made with ❤️ in India 🇮🇳

**⚡ TrustX — Fast · Secure · Trusted UPI Payments**

</div>
