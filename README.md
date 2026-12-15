# karkakasadara
This is a mobile app to correct MAINS paper for TNPSC Group-1 Group-2 exam.
# G1 Mains — Android app + website

TNPSC Group I முதன்மைத் தேர்வுக்கான விடை எழுதும் பயிற்சி app. இதில் app-க்கான அறிமுக website-உம் உள்ளது.

## இந்த project-இல் உள்ளவை

| கோப்பு / folder | என்ன |
|---|---|
| `site/index.html` | App-இன் அறிமுக website: வசதிகள், திரைப்படங்கள், APK பதிவிறக்கம், நிறுவும் முறை, கேள்விகள் |
| `site/app/` | App. உலாவியிலும் வேலை செய்யும்; முகப்புத் திரையில் நிறுவலாம்; இணையம் இல்லாமலும் திறக்கும் |
| `site/privacy.html` | தனியுரிமைக் கொள்கை (Play Store-க்குத் தேவைப்படும்) |
| `android/` | Android app project. கேமரா / படம் தேர்வு, காப்புப் பிரதி சேமிப்பு, back பொத்தான் வசதிகள் உள்ளன |
| `worker.js` | (விருப்பம்) Cloudflare proxy. மற்றவர்களுக்கு app கொடுத்தால் உங்கள் API key-ஐ மறைக்க |
| `.github/workflows/build.yml` | GitHub-இல் APK-ஐ build செய்து website-ஐ வெளியிடும் |

---

## மொபைலிலேயே செய்யும் முறை (GitHub — இலவசம்)

இதற்கு github.com-இல் ஒரு கணக்கு வேண்டும்.

1. **Repository உருவாக்கவும்:** **+ → New repository** → பெயர்: `உங்கள்-username.github.io` (username-ஐ அப்படியே தட்டச்சு செய்யவும்) → **Public** → "Add a README file" என்பதை டிக் செய்யவும் → **Create repository**.
   - வேறு பெயர் வைத்தாலும் பரவாயில்லை. அப்போது website முகவரி `https://username.github.io/பெயர்/` ஆக இருக்கும்.
2. **Pages-ஐ இயக்கவும்:** **Settings → Pages** → Build and deployment → Source: **GitHub Actions**.
3. **Workflow கோப்பைச் சேர்க்கவும்:**
   - **Code → Add file → Create new file**.
   - பெயர் பெட்டியில் `.github/workflows/build.yml` என்று தட்டச்சு செய்யவும்.
   - `build.yml` கோப்பின் முழு உள்ளடக்கத்தையும் ஒட்டி **Commit changes** அழுத்தவும்.
   - இந்த முதல் ஓட்டம் "zip கிடைக்கவில்லை" என்ற எச்சரிக்கையுடன் முடியும். அது இயல்பானதுதான்.
4. **Project-ஐப் பதிவேற்றவும்:** **Add file → Upload files** → `g1mains-project.zip` → **Commit changes**.
5. **காத்திருக்கவும்:** **Actions** பகுதியில் "Build website and Android app" ஓடும் (5–10 நிமிடம்). build, deploy இரண்டும் பச்சை டிக் ஆனால் தயார்.
6. **முடிவு:**
   - Website: `https://உங்கள்-username.github.io`
   - APK: website-இல் உள்ள **Android app பதிவிறக்கு** பொத்தான். அல்லது Actions → அந்த ஓட்டம் → Artifacts → `G1Mains-apk`.

**ஏதாவது மாற்றம் செய்தால்:** புதிய `g1mains-project.zip`-ஐ மீண்டும் பதிவேற்றவும். புதிய APK பழைய app-இன் மேல் நிறுவப்படும்; உங்கள் விடைகள் அழியாது.

## APK-ஐ கைபேசியில் நிறுவுதல்

1. Website-இல் **Android app பதிவிறக்கு** அழுத்தவும்.
2. பதிவிறக்கம் முடிந்ததும் `G1Mains.apk`-ஐத் திறக்கவும்.
3. "இந்த மூலத்திலிருந்து நிறுவ அனுமதி" கேட்டால் அனுமதித்து **Install** அழுத்தவும்.
4. App → **அமைப்புகள்** → API key-ஐ ஒட்டி → **இணைப்பைச் சோதி**.

iPhone-இல் APK வேலை செய்யாது. Safari-இல் website-ஐத் திறந்து **Share → Add to Home Screen** மூலம் சேர்க்கவும்.

## AI இணைப்பு

### உங்களுக்கு மட்டும்
console.anthropic.com-இல் API key உருவாக்கவும். Billing-இல் credits தேவை; இது Claude Pro/Max சந்தாவிலிருந்து தனியானது. பிறகு app-இன் **அமைப்புகள்** பக்கத்தில் key-ஐ ஒட்டவும்.

### நண்பர்கள் / மாணவர்களுக்கு app கொடுத்தால்
ஒவ்வொருவரும் key போடத் தேவையில்லாமல் இருக்க, ஒரு proxy அமைக்கலாம்:

1. **Cloudflare Worker:** dash.cloudflare.com → **Workers & Pages → Create → Create Worker** → பெயர் `g1mains` → **Deploy** → **Edit code** → `worker.js` முழுவதையும் ஒட்டவும் → **Deploy**.
2. **Worker-இன் Settings → Variables and Secrets** பகுதியில் சேர்க்கவும்:
   - `ANTHROPIC_API_KEY` (**Secret**) — உங்கள் key
   - `ACCESS_CODE` (**Secret**) — ஏதாவது ஒரு குறியீடு
   - `ALLOWED_ORIGINS` (**Text**) — `https://உங்கள்-username.github.io,https://appassets.androidplatform.net`
     (இரண்டாவது முகவரி Android app-க்கானது; அதை விடக்கூடாது.)
3. **GitHub repository → Settings → Secrets and variables → Actions → Variables → New repository variable:**
   - `G1_PROXY_URL` — Worker முகவரி (எ.கா. `https://g1mains.yourname.workers.dev`)
   - `G1_ACCESS_CODE` — மேலே அமைத்த அதே குறியீடு
   - `G1_CONTACT_EMAIL` — உங்கள் மின்னஞ்சல் (தனியுரிமைப் பக்கத்தில் காட்டப்படும்)
4. **Actions → Build website and Android app → Run workflow**.

இதன் பிறகு website-உம் APK-உம் தானாக உங்கள் proxy-ஐப் பயன்படுத்தும். **கவனிக்க:**
- எல்லாருடைய மதிப்பீடுகளுக்கும் உங்கள் கணக்கில்தான் கட்டணம் விழும். அதனால் console.anthropic.com-இல் செலவு வரம்பு (spend limit) அமைக்கவும்.
- App-க்குள் வைக்கப்படும் அணுகல் குறியீடு முழு ரகசியம் அல்ல. தெரியாதவர்கள் தவறாகப் பயன்படுத்தாமல் தடுக்க மட்டுமே அது உதவும்.

## பாதுகாப்புக் குறிப்பு — signing key

`android/app/g1mains-practice.jks` என்ற பயிற்சி signing key இந்த project-இலேயே உள்ளது. இதனால் ஒவ்வொரு build-உம் பழைய app-ஐ update செய்ய முடிகிறது. ஆனால் public repository-இல் இருப்பதால் இது ரகசியம் அல்ல. சொந்தப் பயன்பாட்டுக்கும் நண்பர்களுக்கும் இது போதும். **Play Store-க்கு இதைப் பயன்படுத்த வேண்டாம்.**

## Play Store-இல் வெளியிட (பின்னர்)

- Google Play Console கணக்கு வேண்டும் (ஒருமுறைப் பதிவுக் கட்டணம் உண்டு).
- Play Store-க்கு `.aab` கோப்பும் உங்கள் சொந்த ரகசிய signing key-உம் தேவை. இவற்றை GitHub Secrets வழியாக அமைக்கலாம்.
- தனியுரிமைக் கொள்கை URL: `https://உங்கள்-username.github.io/privacy.html`

## கணினியில் Android Studio மூலம் build செய்ய

`android/` folder-ஐ Android Studio-வில் திறந்து **Build → Build APK(s)** அழுத்தவும். App கோப்புகள் ஏற்கனவே `android/app/src/main/assets/www/`-இல் உள்ளன. `site/app/`-இல் மாற்றம் செய்தால், அவற்றை அங்கே மீண்டும் நகலெடுக்கவும்.

## வினாக்களைச் சேர்க்க / மாற்ற

`site/app/index.html`-இல் `const U={` பகுதியில், ஒவ்வொரு அலகின் `q:[ ... ]` பட்டியலில் கீழ்க்கண்ட வடிவில் ஒரு வரி சேர்க்கவும்:

```js
['A', `தமிழ் வினா`, `English question`, 'PYQ 2024'],
```

`A` = 10 மதிப்பெண், 150 சொற்கள். `B` = 15 மதிப்பெண், 250 சொற்கள். கடைசி tag விருப்பமானது.

---

AI வழங்கும் மதிப்பெண் பயிற்சிக்கான மதிப்பீடு மட்டுமே. G1 Mains, TNPSC-உடன் தொடர்பில்லாத சுயாதீனப் பயிற்சிக் கருவி.
