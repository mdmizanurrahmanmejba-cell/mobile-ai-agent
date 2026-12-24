# Mobile AI Agent Starter (Android-first PWA)

## এই সংস্করণে যা আছে
- মোবাইল-ফার্স্ট ড্যাশবোর্ড
- বাংলা টেক্সট ইনপুট
- সমর্থিত Chrome-এ বাংলা ভয়েস-টু-টেক্সট
- কাজের তালিকা LocalStorage-এ সংরক্ষণ
- PWA manifest ও offline cache-এর প্রাথমিক ব্যবস্থা

**গুরুত্বপূর্ণ:** এই Starter এখনো AI মডেলের সঙ্গে সংযুক্ত নয়। "কাজ পাঠান" চাপলে কাজটি ফোনে সংরক্ষিত হয়; এটি নিজে কোড লেখে, ওয়েবসাইটে লগইন করে বা বাইরের কোনো কাজ করে না। পরের ধাপে নিরাপদ backend ও AI API যুক্ত করতে হবে। API key কখনো HTML/JavaScript ফাইলে রাখবেন না।

## Android ফোন থেকে চালানোর সহজ পদ্ধতি
1. ZIP ফাইল Extract করুন।
2. Replit বা অন্য কোনো HTTPS static hosting-এ ফাইলগুলো আপলোড করুন।
3. `index.html` প্রকাশ করুন।
4. Android Chrome-এ প্রকাশিত HTTPS URL খুলুন।
5. Chrome মেনু থেকে **Add to Home screen** বা **Install app** নির্বাচন করুন।
6. মাইক্রোফোন ব্যবহার করলে Chrome-এর microphone permission Allow করুন।

## স্থানীয়ভাবে Termux দিয়ে চালাতে চাইলে
Termux-এ ফোল্ডারে গিয়ে:
```bash
pkg update -y
pkg install python -y
python -m http.server 8000
```
তারপর একই ফোনের ব্রাউজারে `http://127.0.0.1:8000` খুলুন। তবে PWA install এবং microphone-এর জন্য HTTPS hosting বা localhost দরকার; অন্য ডিভাইস থেকে localhost খুলবেন না।

## পরের ধাপ
- Secure backend (API key server-side)
- AI task planning এবং tool permissions
- Project/file workspace
- Code generation ও test runner
- Browser automation
- E-commerce integrations
