# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**DeepSeek Harness के लिए रीड-ओनली इंस्टॉल डॉक्टर और ट्रस्ट लेजर प्लगइन — इंस्टॉल से पहले लोकल `.tgz` को मेमोरी में पार्स कर घोषित क्षमताएँ और R0–R3 जोखिम निकालता है, स्नैपशॉट की जाँच करता है और विफल लॉग का कारण बताता है।**

![DeepSeek Harness Web UI में dsh-policy-ledger टूल कार्ड](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0` (`0.4.1-alpha.1` PTC डिफ़ॉल्ट संगत) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · इन-मेमोरी पार्सर · डिफ़ॉल्ट रीड-ओनली

### इंस्टॉल के बाद पहला प्रॉम्प्ट

> बिल्ट-इन सैंपल से इंस्टॉल जाँच चलाएँ: इस पैकेज की क्षमताएँ क्या हैं, जोखिम स्तर क्या है, और विफल लॉग पंक्ति का कारण क्या है?

## परिचय

`dsh-policy-ledger` थर्ड-पार्टी DeepSeek Harness (DSH) प्लगइन इंस्टॉल करने से पहले रीड-ओनली जाँच करता है। यह लोकल npm `.tgz` को डिस्क पर निकाले या कोड चलाए बिना मेमोरी में पार्स करता है और घोषित tools, bundle/client/bin/skill, बिल्ड स्क्रिप्ट, आउटबाउंड होस्ट तथा क्रेडेंशियल संदर्भ निकालकर R0–R3 जोखिम स्तर तय करता है।

इंस्टॉल विफल होने पर `install_diagnose` लॉग को `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown` चरणों में बाँटता है और त्रुटि कोड, मूल कारण, 3 सुधार कदम तथा विश्वास स्तर लौटाता है। `install_bundle` संवेदनशील मान छिपाकर ZIP साक्ष्य बंडल बनाता है।

## त्वरित शुरुआत

DeepSeek Harness प्रोफ़ाइल में प्लगइन इंस्टॉल करें:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

पंजीकरण सत्यापित करें और सैंपल चलाएँ:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## मुख्य क्षमताएँ

- **इन-मेमोरी क्षमता स्नैपशॉट (`trust_capability_snapshot`)**: डिस्क अनपैक या कोड निष्पादन के बिना `.tgz` से घोषित क्षमताएँ और R0–R3 जोखिम निकालता है।
- **नियतात्मक R0–R3 जोखिम मूल्यांकन (`trust_risk_report` / `trust_risk_matrix`)**: निश्चित भार के आधार पर R0–R3 स्कोर और मल्टी-पैकेज जोखिम मैट्रिक्स बनाता है।
- **स्नैपशॉट तुलना और tarball सत्यापन (`trust_diff` / `trust_assert_tarball`)**: क्षमताओं के अंतर की तुलना करता है और `.tgz` को पुनः पढ़कर `pass` / `missing` / `extra` / `changed` जाँचता है।
- **इंस्टॉल लॉग निदान और पर्यावरण प्रोब (`install_diagnose` / `install_probe`)**: विफल चरण पहचानता है और केवल `network: true` देने पर 5 सेकंड टाइमआउट के साथ registry कनेक्टिविटी जाँचता है।
- **रेडैक्टेड साक्ष्य ZIP (`install_bundle`, R1 लोकल लेखन)**: `token` / `secret` / `password` / `api_key` को `<redacted>` से बदलकर SHA-256 मैनिफेस्ट के साथ पैक करता है।

## कार्य प्रणाली

![dsh-policy-ledger क्षमता और लॉग लेजर आरेख](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **क्षमता लेजर**: `fflate` से मेमोरी में `.tgz` पार्स कर (8 MiB इनपुट / 32 MiB अनपैक / 5000 एंट्री सीमा) `trust` स्टोरेज की `snapshots` तालिका में सहेजता है।
2. **लॉग लेजर**: इंस्टॉल लॉग का विश्लेषण कर `incidents` तालिका में दर्ज करता है।
3. **मिलान और निर्यात**: `trust_diff` / `trust_assert_tarball` से सत्यापन या रेडैक्टेड ZIP निर्यात।

![dsh-policy-ledger quickstart आउटपुट](docs/assets/quickstart.png)

## कमांड, टूल और इंटरफ़ेस

यह 9 एजेंट टूल और `dsh-policy-ledger` CLI प्रदान करता है:

| टूल नाम | जोखिम | विवरण |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | `.tgz` का इन-मेमोरी विश्लेषण कर स्नैपशॉट और R0–R3 जोखिम बनाना |
| `trust_diff` | R0 | दो स्नैपशॉट के बीच क्षमता परिवर्तन और जोखिम वृद्धि की तुलना |
| `trust_assert_tarball` / `trust_assert` | R0 | `.tgz` पुनः पढ़कर स्नैपशॉट संगति की जाँच |
| `trust_risk_report` / `trust_risk_matrix` | R0 | एकल पैकेज जोखिम विवरण या फ़्लीट जोखिम मैट्रिक्स |
| `install_diagnose` / `install_probe` | R0 | इंस्टॉल लॉग चरण निदान और पर्यावरण/वैकल्पिक नेटवर्क प्रोब |
| `install_bundle` | R1 | रेडैक्टेड साक्ष्य ZIP लिखना (`$DSH_TRUST_HOME/bundles/`) |

पूर्ण विवरण [docs/configuration.md](docs/configuration.md) में देखें।

## कॉन्फ़िगरेशन

कोई Schemastery कॉन्फ़िग कुंजी नहीं है; रनटाइम पथ सीमाएँ तीन पर्यावरण चर से नियंत्रित होती हैं ([docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: साक्ष्य बंडल `bundles/*.zip` और लेखन जाँच रूट (डिफ़ॉल्ट `$DSH_HOME/storages/dsh-policy-ledger`)।
- `DSH_TRUST_INPUT_ROOTS`: `.tgz` और लॉग पढ़ने के लिए अनुमत इनपुट रूट सूची (सीमा से बाहर होने पर `E_TRUST_PATH_NOT_ALLOWED`)।
- `DSH_HOME`: होस्ट स्टोरेज रूट फ़ॉलबैक।

## सुरक्षा सीमाएँ, अनुमतियाँ और ज्ञात सीमाएँ

- **लक्ष्य पैकेज कोड नहीं चलता**: डिस्क पर अनपैक नहीं होता और `postinstall` स्क्रिप्ट नहीं चलती।
- **सख्त आर्काइव सीमाएँ**: `.tgz` सीमा `8 MiB` (`E_TRUST_ARCHIVE_LIMIT`), अनपैक सीमा `32 MiB`, tar एंट्री सीमा `5000` (`E_TRUST_TARBALL_LIMIT`)।
- **सुरक्षा प्रमाणन नहीं**: R0–R3 केवल स्थैतिक घोषणाओं पर आधारित है और मैनुअल कोड ऑडिट का विकल्प नहीं है।

## संगतता

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0` (`0.4.1-alpha.1` PTC डिफ़ॉल्ट संगत)
- **Node.js**: `^24.22.3 || >=26.13.1`
- **रनटाइम निर्भरताएँ**: `fflate`, `zod`

## विस्तार और उन्नत उपयोग

- प्रोडक्शन में स्कैन पथ सीमित करने हेतु `DSH_TRUST_INPUT_ROOTS` सेट करें।
- समस्या निवारण के लिए [TROUBLESHOOTING.md](TROUBLESHOOTING.md) देखें।

## अक्सर पूछे जाने वाले प्रश्न

**क्या यह विफल प्लगइन को स्वतः ब्लॉक या ठीक करता है?** नहीं, यह केवल रीड-ओनली निदान और ट्रस्ट लेजर प्रदान करता है (`install_bundle` केवल रेडैक्टेड ZIP लिखता है)।

**क्या `install_probe` डिफ़ॉल्ट रूप से नेटवर्क उपयोग करता है?** नहीं, केवल `network: true` देने पर 5 सेकंड टाइमआउट जाँच चलती है।

**पुराने `dsh-install-audit` / `dsh-install-ledger` से संबंध?** वे `2026-12-06` को अप्रचलित हो गए; नए उपयोगकर्ता `dsh-policy-ledger` का उपयोग करें।

## इकोसिस्टम और इंटरऑपरेबिलिटी

`dsh-policy-ledger` PerryLink DSH प्लगइन परिवार का हिस्सा है। पूर्ण सूची [docs/family.md](docs/family.md) में है।

## विकास और लाइसेंस

```bash
pnpm install --frozen-lockfile
pnpm run check
```

लाइसेंस: [Apache-2.0](LICENSE)।
