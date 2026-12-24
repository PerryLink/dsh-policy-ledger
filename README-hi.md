# dsh-policy-ledger

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[English](README-en.md) | [简体中文](README.md) | हिन्दी

**DeepSeek Harness के लिए केवल-पठन इंस्टॉल डॉक्टर और ट्रस्ट लेजर — मेमोरी में स्थानीय `.tgz` टारबॉल से घोषित क्षमताएँ और R0–R3 जोखिम निकालता है, स्नैपशॉट संगति सत्यापित करता है, और इंस्टॉल लॉग का निदान करता है।**

![dsh-policy-ledger real tool card rendered in the DeepSeek Harness Web UI](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

<!-- automd:compat -->
DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · In-memory parser · Read-only default
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm कुल डाउनलोड: **5,844** (2026-10-31 से 2026-12-21, [आधिकारिक API](https://api.npmjs.org/downloads/point/2026-10-31:2026-12-21/dsh-policy-ledger); npm आधिकारिक गणना, CI/मिरर/बॉट सहित)
<!-- /automd:npm-downloads -->

## अवलोकन

`dsh-policy-ledger` पैकेज कोड चलाए बिना या डिस्क पर टारबॉल निकाले बिना इंस्टॉलेशन से पहले तृतीय-पक्ष DeepSeek Harness (DSH) पैकेजों का निरीक्षण करता है। यह घोषित टूल, bundle/client/bin/skill प्रविष्टियाँ, बिल्ड स्क्रिप्ट, आउटबाउंड होस्ट और क्रेडेंशियल संदर्भ निकालने के लिए मेमोरी में स्थानीय `.tgz` अभिलेखागार को पार्स करता है, और प्रत्येक पैकेज को `R0` से `R3` तक स्कोर करता है।

जब कोई इंस्टॉलेशन विफल होता है, तो `install_diagnose` कच्चे इंस्टॉल लॉग को त्रुटि कोड, मूल कारण, तीन कार्रवाई योग्य अगले कदम और विश्वास के साथ `resolve`, `fetch`, `extract`, `link`, `build`, `activate`, या `unknown` में वर्गीकृत करता है — और `install_bundle` एक संपादित (redacted) साक्ष्य ZIP निर्यात करता है।

## त्वरित शुरुआत

अपने DeepSeek Harness प्रोफ़ाइल में प्लगइन इंस्टॉल करें:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

पंजीकरण सत्यापित करें और बंडल किया गया सिंथेटिक क्विकस्टार्ट चलाएँ:

```bash
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
node samples/quickstart/run.mjs
```

फिर अपने DSH एजेंट से बंडल किए गए नमूने पर क्षमता स्नैपशॉट, टारबॉल सत्यापन और इंस्टॉल-लॉग निदान चलाने के लिए कहें।

## मुख्य क्षमताएँ

- **इन-मेमोरी क्षमता स्नैपशॉट (`trust_capability_snapshot`)**: डिस्क को छुए बिना या कोड चलाए बिना `name`, `version`, `integrity`, `risk`, `caps`, `tool_names`, `outbound_hosts`, `cred_refs`, `build_scripts`, और `unknowns` निकालता है।
- **नियतात्मक R0–R3 स्कोरिंग (`trust_risk_report` / `trust_risk_matrix`)**: bundle/client/bin (प्रत्येक `+1`) और बिल्ड स्क्रिप्ट/आउटबाउंड होस्ट/क्रेडेंशियल संदर्भ (प्रत्येक `+2`) को `R0`–`R3` में स्कोर करता है, साथ ही फ्लीट-व्यापी जोखिम मैट्रिक्स प्रदान करता है।
- **स्नैपशॉट डिफ़ और टारबॉल सत्यापन (`trust_diff` / `trust_assert_tarball`)**: स्नैपशॉट में जोड़ी/हटाई गई क्षमताओं और जोखिम वृद्धि को ट्रैक करता है, और गलत पास के बिना `pass` / `missing` / `extra` / `changed` सत्यापित करने के लिए टारबॉल को फिर से पढ़ता है।
- **इंस्टॉल-लॉग निदान और पर्यावरण जाँच (`install_diagnose` / `install_probe`)**: मूल कारणों और तीन कार्रवाइयों के साथ चरण के अनुसार विफलताओं को वर्गीकृत करता है; डिस्क, लेखन अनुमतियाँ, प्रॉक्सी env, `node`/`pnpm`, और एक वैकल्पिक 5 सेकंड का रजिस्ट्री पिंग (`network: true`) जाँचता है।
- **संपादित साक्ष्य ZIP (`install_bundle`, R1 स्थानीय लेखन)**: `token`, `secret`, `password`, और `api_key` मानों को `<redacted>` से बदलता है और SHA-256 हैश के साथ `incident.json`, `log.redacted.txt`, और `manifest.json` को बंडल करता है।

## यह कैसे काम करता है

![dsh-policy-ledger capability ledger and install-log architecture](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **क्षमता लेजर**: सख्त आकार/प्रविष्टि सीमाओं (`8 MiB` इनपुट, `32 MiB` डीकंप्रेस्ड, `5000` प्रविष्टियाँ) के तहत `fflate` के साथ मेमोरी में `.tgz` अभिलेखागार को पार्स करता है और होस्ट `trust` स्टोरेज डोमेन में डी-डुप्लिकेटेड स्नैपशॉट सहेजता है।
2. **घटना लेजर**: इंस्टॉल लॉग को विफलता चरणों में वर्गीकृत करता है और घटना रिकॉर्ड संग्रहीत करता है।
3. **मिलान और साक्ष्य निर्यात**: संग्रहीत स्नैपशॉट के विरुद्ध `trust_diff` / `trust_assert_tarball` चलाता है या साझा करने के लिए संपादित ZIP बंडल उत्सर्जित करता है।

![dsh-policy-ledger quickstart real CLI output](docs/assets/quickstart.png)

## कमांड, टूल और UI

`dsh-policy-ledger` नौ एजेंट टूल (एक अप्रचलित उपनाम सहित) पंजीकृत करता है और `dsh-policy-ledger` CLI प्रदान करता है:

| टूल | जोखिम | उद्देश्य |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | मेमोरी में स्थानीय `.tgz` पार्स करें और घोषित क्षमताएँ + R0–R3 जोखिम रिकॉर्ड करें |
| `trust_diff` | R0 | क्षमता परिवर्तनों और जोखिम वृद्धि के लिए दो सहेजे गए स्नैपशॉट की तुलना करें |
| `trust_assert_tarball` / `trust_assert` | R0 | `.tgz` को फिर से पढ़ें और स्नैपशॉट के विरुद्ध संगति सत्यापित करें (`trust_assert` एक अप्रचलित उपनाम है) |
| `trust_risk_report` / `trust_risk_matrix` | R0 | जोखिम कारकों का विवरण दें या फ्लीट R0–R3 वितरण का सारांश प्रस्तुत करें |
| `install_diagnose` / `install_probe` | R0 | चरण के अनुसार इंस्टॉल लॉग का निदान करें और स्थानीय पर्यावरण की जाँच करें (वैकल्पिक नेटवर्क पिंग) |
| `install_bundle` | R1 | `$DSH_TRUST_HOME/bundles/` में संपादित घटना ZIP लिखें |

पूर्ण पर्यावरण चर, कठोर सीमाएँ और टूल विवरण [docs/configuration.md](docs/configuration.md) में हैं।

## कॉन्फ़िगरेशन

किसी Schemastery कॉन्फ़िगरेशन कुंजी की आवश्यकता नहीं है; `cordis.patch.yml` एक पंक्ति जोड़ता है। रनटाइम पथ तीन पर्यावरण चरों द्वारा नियंत्रित होते हैं ([docs/configuration.md](docs/configuration.md) देखें):

- `DSH_TRUST_HOME`: `bundles/*.zip` और प्रोब लेखन जाँच के लिए रूट निर्देशिका (डिफ़ॉल्ट `$DSH_HOME/storages/dsh-policy-ledger`)।
- `DSH_TRUST_INPUT_ROOTS`: `.tgz` और लॉग इनपुट के लिए अनुमत रूट निर्देशिकाएँ (डिफ़ॉल्ट होस्ट `cwd`; रूट के बाहर के पथ `E_TRUST_PATH_NOT_ALLOWED` के साथ विफल होते हैं)।
- `DSH_HOME`: होस्ट स्टोरेज रूट फ़ॉलबैक।

## सुरक्षा सीमाएँ, अनुमतियाँ और ज्ञात सीमाएँ

- **लक्ष्य पैकेजों का शून्य निष्पादन**: डिस्क पर निकाले बिना या इंस्टॉल स्क्रिप्ट चलाए बिना टारबॉल को शुद्ध रूप से मेमोरी में पार्स करता है।
- **आर्काइव बम सुरक्षा**: `8 MiB` `.tgz`, `32 MiB` डीकंप्रेस्ड, और `5000` प्रविष्टि सीमाएँ लागू करता है (`E_TRUST_ARCHIVE_LIMIT` / `E_TRUST_TARBALL_LIMIT`)।
- **नैदानिक संकेत, सुरक्षा प्रमाणन नहीं**: R0–R3 केवल घोषित सतहों को दर्शाता है और प्रवर्तन गेट के रूप में कार्य नहीं करता।
- **अल्फ़ा स्थिति**: सिंथेटिक फ़िक्स्चर और `pnpm gate:sku03` / `ACCEPTANCE.csv` के माध्यम से सत्यापित।

## संगतता

- **DeepSeek Harness**: `>=0.4.0-alpha.1 <0.5.0-0`
- **Node.js**: `>=24.9.0 <25`
- **रनटाइम निर्भरताएँ**: `fflate`, `zod`

## एक्सटेंशन और उन्नत उपयोग

- **स्कैन योग्य रूट प्रतिबंधित करें**: टारबॉल और लॉग पठन को स्वीकृत निर्देशिकाओं तक सीमित करने के लिए स्पष्ट रूप से `DSH_TRUST_INPUT_ROOTS` (Windows पर `;`, POSIX पर `:`) सेट करें।
- **समस्या निवारण**: इंस्टॉल और अनुमति पुनर्प्राप्ति चरणों के लिए [TROUBLESHOOTING.md](TROUBLESHOOTING.md) देखें।

## अक्सर पूछे जाने वाले प्रश्न

**क्या `dsh-policy-ledger` विफल इंस्टॉल को स्वचालित रूप से ब्लॉक या मरम्मत करता है?**
नहीं। यह एक केवल-पठन नैदानिक और ट्रस्ट लेजर है (केवल `install_bundle` स्थानीय संपादित ZIP लिखता है); यह कभी टारबॉल नहीं बदलता या रनटाइम नीति गेट लागू नहीं करता।

**क्या `install_probe` डिफ़ॉल्ट रूप से नेटवर्क अनुरोध करता है?**
नहीं। नेटवर्क कनेक्टिविटी तभी जाँची जाती है जब आप स्पष्ट रूप से `network: true` पास करते हैं (5-सेकंड टाइमआउट)।

**यह `dsh-install-audit` और `dsh-install-ledger` से कैसे संबंधित है?**
`dsh-install-audit` और `dsh-install-ledger` दोनों को `2026-12-06` को अप्रचलित कर दिया गया; `dsh-policy-ledger` इनका एकीकृत उत्तराधिकारी है।

## इकोसिस्टम और अंतरसंचालनीयता

`dsh-policy-ledger` PerryLink DeepSeek Harness प्लगइन परिवार में एकीकृत इंस्टॉल-डॉक्टर और ट्रस्ट-लेजर प्लगइन है। पूर्ण PerryLink प्लगइन कैटलॉग के लिए [docs/family.md](docs/family.md) देखें।

## विकास और लाइसेंस

```bash
pnpm install --frozen-lockfile
pnpm run check
```

[Apache-2.0](LICENSE) लाइसेंस के तहत लाइसेंस प्राप्त।

<!-- automd:footer -->
