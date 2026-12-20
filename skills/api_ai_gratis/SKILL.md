# API AI Gratis

Router lokal + laporan lengkap: `~/workspace/free-ai-apis/` (`router.py`, `config.example.json`, `LAPORAN.md`). Baca LAPORAN.md sebelum mengubah urutan fallback. Terakhir diverifikasi 20 Desember 2026 (riset tokengratis.id).

## Aturan verifikasi (pelajaran tokengratis.id)

- Agregator (tokengratis.id, freellm.net, repo awesome-*) adalah peta, bukan bukti. Klaimnya sering basi: free tier yang sudah dicabut (Mistral, LLM7, Chutes, Glhf) masih terdaftar sebagai gratis.
- Sebelum provider masuk router, verifikasi ke docs/pricing RESMI provider: model gratis, limit, syarat kartu/bayar, base URL.
- Saringan wajib: tanpa pembayaran, tanpa kartu kredit (termasuk "card check" verifikasi), gratis permanen atau kuota terbarukan berkala — bukan trial/promo terbatas waktu (Agnes, OpenCode Zen, Cline gugur di sini).
- Waspadai syarat tersembunyi di docs/privacy, bukan halaman marketing: verifikasi nomor HP (Gonka), verifikasi identitas negara tertentu (ModelScope, SiliconFlow .cn), GitHub umur minimum (Vaaya ≥90 hari, Runcrate ≥30 hari).
- Jangan daftar akun atau buat API key atas nama Quetta. Key dibuat Quetta sendiri, disimpan di `.env`, tidak pernah lewat chat.

## Provider terverifikasi (12)

Semua OpenAI-compatible. Urutan fallback per alias ada di `config.example.json`.

| Provider | Model config | Limit | Env key |
|---|---|---|---|
| Google Gemini | gemini-3.8-flash | tidak dipublikasikan tetap | GEMINI_API_KEY |
| Z.AI | glm-4.7-flash | konkurensi dinamis | ZAI_API_KEY |
| Groq | openai/gpt-oss-120b / 20b | 10 RPM, 100/hari, 8K TPM | GROQ_API_KEY |
| OpenRouter | z-ai/glm-5.3:free dll | 20 RPM, 50/hari | OPENROUTER_API_KEY |
| Cloudflare Workers AI | @cf/openai/gpt-oss-120b | 10K Neurons/hari | CLOUDFLARE_API_TOKEN |
| NVIDIA NIM | z-ai/glm-5.3-flash | ~40 RPM, prototyping | NVIDIA_API_KEY |
| Vaaya | openai/gpt-oss-120b:free | 200K tok/hari, 30 RPM | VAAYA_API_KEY |
| Cohere | command-a-03-2025 | trial 1.000 calls/bln, 20 RPM | COHERE_API_KEY |
| CLōD | clod/gpt-oss-120b | 50 req + 200K tok/hari | CLOD_API_KEY |
| BlockRun | nvidia/nemotron-3.5-lightning | no-account, per IP | — |
| Kilo Gateway | kilo-auto/free | no-account, 200 req/jam/IP | — |
| OVH anonim | gpt-oss-120b | 2 RPM/IP | — |

Alias: `free-code` (coding/animasi), `free-research` (dokumen panjang), `free-fast` (tugas kecil), `free-auto` (umum). Router fallback otomatis saat 429/402/408/5xx/timeout, cooldown menghormati Retry-After, provider tanpa key di-skip.

## Privasi model gratis

- Anggap prompt di provider gratis bisa di-log dan dipakai training (Gemini free tier, Kilo Auto Free, OpenRouter upstream, Cohere trial, CLōD default log). Jangan kirim kode privat, data sensitif, atau project belum publik tanpa izin Quetta.
- Provider broker/marketplace GPU (Gonka, Inpherio) tidak dimasukkan: prompt diproses mesin pihak ketiga/orang asing.
- Model gratis tidak punya browsing: untuk riset, Sitiku verifikasi sumber primer dulu, model hanya merangkum teks yang diberikan. Angka dari ingatan model bukan fakta.

## Hemat kuota

- Model kuat hanya untuk keputusan; eksekusi rutin ke `free-fast`. Edit diff kecil, bukan generate ulang file utuh. Chunk dokumen panjang. Jangan retry membabi buta (request gagal OpenRouter tetap menghitung kuota). Satu akun satu kuota — jangan multi-akun mengakali limit (melanggar ToS).
