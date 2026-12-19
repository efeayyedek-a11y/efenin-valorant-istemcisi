# Derleme (Windows)

Gerekenler (bir kez kurulur):
1. Node.js 20+  ->  https://nodejs.org
2. pnpm         ->  `npm i -g pnpm`
3. Rust (MSVC)  ->  https://rustup.rs  (kurulum sırasında "Visual Studio C++ Build Tools" istenirse kur: "Desktop development with C++")
4. WebView2 (Windows 10/11'de genelde yüklü)

Adımlar (proje klasöründe PowerShell):
    pnpm install
    pnpm tauri:build

İlk Rust derlemesi 5-15 dk sürer. Çıktı:
    src-tauri\target\release\valorant-tracker.exe            (doğrudan çalışır)
    src-tauri\target\release\bundle\nsis\*-setup.exe         (kurulum dosyası)

Geliştirme modu:  pnpm tauri:dev

Notlar:
- Valorant açıkken Riot istemcisinin yerel API'sine bağlanır; oyun kapalıysa "bekleniyor" durumunda kalır.
- Telemetri, telemetry.local.json olmadığı için kapalıdır.
- Otomatik güncelleme yazarın GitHub sürümlerine bakar (src-tauri/tauri.conf.json -> plugins.updater).
