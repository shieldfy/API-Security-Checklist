[English](./README.md) | [繁中版](./README-tw.md) | [简中版](./README-zh.md) | [العربية](./README-ar.md) | [Azərbaycan](./README-az.md) | [Български](./README-bg.md) | [বাংলা](./README-bn.md) | [Català](./README-ca.md) | [Čeština](./README-cs.md) | [Deutsch](./README-de.md) | [Ελληνικά](./README-el.md) | [Español](./README-es.md) | [فارسی](./README-fa.md) | [Français](./README-fr.md) | [हिंदी](./README-hi.md) | [Indonesia](./README-id.md) | [Italiano](./README-it.md) | [日本語](./README-ja.md) | [한국어](./README-ko.md) | [ພາສາລາວ](./README-lo.md) | [Македонски](./README-mk.md) | [മലയാളം](./README-ml.md) | [Монгол](./README-mn.md) | [Nederlands](./README-nl.md) | [Polski](./README-pl.md) | [Português (Brasil)](./README-pt_BR.md) | [Русский](./README-ru.md) | [ไทย](./README-th.md) | [Türkçe](./README-tr.md) | [Українська](./README-uk.md) | [Tiếng Việt](./README-vi.md)

# API பாதுகாப்பு சரிபார்ப்பு பட்டியல்

உங்கள் API-ஐ வடிவமைக்கும், சோதிக்கும் மற்றும் வெளியிடும் போது கடைபிடிக்க வேண்டிய மிக முக்கியமான பாதுகாப்பு நடவடிக்கைகளின் சரிபார்ப்பு பட்டியல்.

---

## அங்கீகாரம் (Authentication)

- [ ] `Basic Auth`-ஐ பயன்படுத்த வேண்டாம். அதற்குப் பதிலாக தரநிலையான அங்கீகார முறையைப் பயன்படுத்தவும்.
- [ ] `Authentication`, `token generation`, `password storage` ஆகியவற்றை புதிதாக உருவாக்க வேண்டாம். தரநிலைகளைப் பயன்படுத்தவும்.
- [ ] உள்நுழைவில் `Max Retry` மற்றும் jail அம்சங்களைப் பயன்படுத்தவும்.
- [ ] அனைத்து முக்கியமான தரவுகளுக்கும் குறியாக்கத்தைப் (encryption) பயன்படுத்தவும்.

## அணுகல் (Access)

- [ ] DDoS / brute-force தாக்குதல்களைத் தவிர்க்க கோரிக்கைகளை வரம்பிடவும் (Throttling).
- [ ] MITM (Man in the Middle Attack) தவிர்க்க, சர்வர் பக்கத்தில் TLS 1.2+ மற்றும் பாதுகாப்பான ciphers உடன் HTTPS பயன்படுத்தவும்; மேலும் `Host` header SNI-க்கு பொருந்துகிறதா என்பதை உறுதிப்படுத்தவும்.
- [ ] SSL Strip தாக்குதல்களைத் தவிர்க்க, SSL உடன் `HSTS` header பயன்படுத்தவும்.
- [ ] directory listings-ஐ முடக்கவும்.
- [ ] தனிப்பட்ட API-களுக்கு, safelisted IP/host-களில் இருந்து மட்டும் அணுகலை அனுமதிக்கவும்.

## அதிகாரமளித்தல் (Authorization)

### OAuth

- [ ] safelisted URL-களை மட்டும் அனுமதிக்க, `redirect_uri`-ஐ எப்போதும் சர்வர் பக்கத்தில் சரிபார்க்கவும்.
- [ ] எப்போதும் tokens-க்கு பதிலாக code-ஐ பரிமாறவும் முயற்சிக்கவும் (`response_type=token` அனுமதிக்க வேண்டாம்).
- [ ] OAuth அங்கீகாரச் செயல்பாட்டில் CSRF-ஐத் தடுக்க, random hash உடன் `state` parameter பயன்படுத்தவும்.
- [ ] இயல்புநிலை scope-ஐ வரையறுத்து, ஒவ்வொரு பயன்பாட்டிற்கும் scope parameters-ஐ சரிபார்க்கவும்.

## உள்ளீடு (Input)

- [ ] செயல்பாட்டிற்கேற்ப சரியான HTTP method-ஐப் பயன்படுத்தவும்: `GET (read)`, `POST (create)`, `PUT/PATCH (replace/update)`, மற்றும் `DELETE (to delete a record)`; கோரப்பட்ட resource-க்கு கோரப்பட்ட method பொருத்தமற்றதாக இருந்தால் `405 Method Not Allowed` என பதிலளிக்கவும்.
- [ ] request Accept header-இல் `content-type`-ஐ சரிபார்க்கவும் (Content Negotiation), உங்கள் ஆதரவு வடிவங்களை மட்டும் அனுமதிக்கவும் (எ.கா., `application/xml`, `application/json`, போன்றவை); பொருந்தவில்லை என்றால் `406 Not Acceptable` என பதிலளிக்கவும்.
- [ ] நீங்கள் ஏற்கும் posted data-வின் `content-type`-ஐச் சரிபார்க்கவும் (எ.கா., `application/x-www-form-urlencoded`, `multipart/form-data`, `application/json`, போன்றவை).
- [ ] பொதுவான பாதிப்புகளைத் தவிர்க்க பயனர் உள்ளீட்டைச் சரிபார்க்கவும் (எ.கா., `XSS`, `SQL-Injection`, `Remote Code Execution`, போன்றவை).
- [ ] URL-இல் `credentials`, `Passwords`, `security tokens`, அல்லது `API keys` போன்ற முக்கியமான தரவுகளைப் பயன்படுத்த வேண்டாம்; தரநிலையான Authorization header-ஐப் பயன்படுத்தவும்.
- [ ] சர்வர் பக்க குறியாக்கத்தை மட்டுமே பயன்படுத்தவும்.
- [ ] caching, Rate Limit கொள்கைகள் (எ.கா., `Quota`, `Spike Arrest`, அல்லது `Concurrent Rate Limit`) மற்றும் API resources-ஐ dynamic-ஆக deploy செய்ய API Gateway சேவையைப் பயன்படுத்தவும்.

## செயலாக்கம் (Processing)

- [ ] பலவீனமான அங்கீகார செயல்முறையைத் தவிர்க்க, அனைத்து endpoints-ம் authentication-க்குப் பின்னால் பாதுகாக்கப்பட்டுள்ளதா எனச் சரிபார்க்கவும்.
- [ ] பயனரின் சொந்த resource ID-ஐத் தவிர்க்கவும். `/user/654321/orders`-க்குப் பதிலாக `/me/orders` பயன்படுத்தவும்.
- [ ] ID-களை தானாக அதிகரிக்க வேண்டாம். அதற்குப் பதிலாக `UUID` பயன்படுத்தவும்.
- [ ] XML தரவைப் பாகுபடுத்தினால், `XXE` (XML external entity attack) தவிர்க்க entity parsing இயக்கப்படவில்லை என உறுதிப்படுத்தவும்.
- [ ] XML, YAML அல்லது anchors மற்றும் refs கொண்ட பிற மொழிகளைப் பாகுபடுத்தினால், அதிவேக entity expansion தாக்குதல் மூலம் `Billion Laughs/XML bomb` தவிர்க்க entity expansion இயக்கப்படவில்லை என உறுதிப்படுத்தவும்.
- [ ] கோப்புப் பதிவேற்றங்களுக்கு CDN பயன்படுத்தவும்.
- [ ] பெரிய அளவிலான தரவுகளைக் கையாளும் போது, முடிந்தவரை பின்னணியில் செயலாக்க Workers மற்றும் Queues பயன்படுத்தி, HTTP Blocking தவிர்க்க விரைவாக பதிலளிக்கவும்.
- [ ] DEBUG பயன்முறையை முடக்க மறந்துவிடாதீர்கள்.
- [ ] கிடைக்கும் போது non-executable stacks பயன்படுத்தவும்.

## வெளியீடு (Output)

- [ ] `X-Content-Type-Options: nosniff` header அனுப்பவும்.
- [ ] `X-Frame-Options: deny` header அனுப்பவும்.
- [ ] `Content-Security-Policy: default-src 'none'` header அனுப்பவும்.
- [ ] fingerprinting headers-ஐ நீக்கவும் - `X-Powered-By`, `Server`, `X-AspNet-Version`, போன்றவை.
- [ ] உங்கள் பதிலுக்கு `content-type`-ஐ கட்டாயப்படுத்தவும். நீங்கள் `application/json` திருப்பினால், உங்கள் `content-type` பதில் `application/json` ஆக இருக்க வேண்டும்.
- [ ] implementation விவரங்களை வெளிப்படுத்தக்கூடிய அளவுக்கு விரிவான பிழைச் செய்திகளை client-க்கு திருப்ப வேண்டாம்; பொதுவான செய்திகளைப் பயன்படுத்தவும், விரிவான தகவல்களை சர்வர் பக்கத்தில் மட்டும் பதிவு செய்யவும்.
- [ ] `credentials`, `passwords`, அல்லது `security tokens` போன்ற முக்கியமான தரவுகளைத் திருப்ப வேண்டாம்.
- [ ] முடிக்கப்பட்ட செயல்பாட்டிற்கேற்ப சரியான status code-ஐத் திருப்பவும் (எ.கா., `200 OK`, `400 Bad Request`, `401 Unauthorized`, `405 Method Not Allowed`, போன்றவை).

## CI & CD

- [ ] unit/integration test பரப்பளவுடன் உங்கள் வடிவமைப்பு மற்றும் செயலாக்கத்தை தணிக்கை செய்யவும்.
- [ ] code review செயல்முறையைப் பயன்படுத்தவும், சுய-அங்கீகாரத்தைப் (self-approval) புறக்கணிக்கவும்.
- [ ] production-க்கு push செய்வதற்கு முன், vendor libraries மற்றும் பிற dependencies உட்பட உங்கள் சேவைகளின் அனைத்து கூறுகளும் AV மென்பொருளால் static-ஆக ஸ்கேன் செய்யப்படுவதை உறுதிப்படுத்தவும்.
- [ ] உங்கள் code-ல் தொடர்ந்து பாதுகாப்பு சோதனைகளை (static/dynamic analysis) இயக்கவும்.
- [ ] உங்கள் dependencies (மென்பொருள் மற்றும் OS இரண்டும்) அறியப்பட்ட பாதிப்புகளுக்கு எனச் சரிபார்க்கவும்.
- [ ] deployments-க்கு rollback தீர்வை வடிவமைக்கவும்.

## கண்காணிப்பு (Monitoring)

- [ ] அனைத்து சேவைகள் மற்றும் கூறுகளுக்கும் மையப்படுத்தப்பட்ட உள்நுழைவுகளைப் பயன்படுத்தவும்.
- [ ] அனைத்து traffic, errors, requests, மற்றும் responses-ஐ கண்காணிக்க agents பயன்படுத்தவும்.
- [ ] SMS, Slack, Email, Telegram, Kibana, Cloudwatch, போன்றவற்றுக்கு alerts பயன்படுத்தவும்.
- [ ] credit cards, passwords, PINs போன்ற முக்கியமான தரவுகளை நீங்கள் பதிவு செய்யவில்லை என உறுதிப்படுத்தவும்.
- [ ] உங்கள் API requests மற்றும் instances-ஐக் கண்காணிக்க IDS மற்றும்/அல்லது IPS அமைப்பைப் பயன்படுத்தவும்.

---

## மேலும் பார்க்க:

- [yosriady/api-development-tools](https://github.com/yosriady/api-development-tools) - RESTful HTTP+JSON API-களை உருவாக்குவதற்கான பயனுள்ள வளங்களின் தொகுப்பு.
- JWT தேவையில்லை; random-ஆக உருவாக்கப்பட்ட API key-ஐப் பயன்படுத்தவும். Asymmetric encryption அல்லது tamper prevention தேவைப்பட்டால், [இங்கே JWT-க்கு சில மாற்றுகள் உள்ளன](https://kevin.burke.dev/kevin/things-to-use-instead-of-jwt/).

---

## API பாதுகாப்பு சிறந்த நடைமுறைகள் (மேம்பட்டது)

### Rate Limiting & தவறான பயன்பாட்டைத் தடுத்தல்

- [ ] ஒவ்வொரு API key மற்றும் IP-க்கும் sliding window rate limiting செயல்படுத்தவும்.
- [ ] தொடர்ச்சியான தோல்வியடைந்த authentication முயற்சிகளுக்கு exponential backoff பயன்படுத்தவும்.
- [ ] சந்தேகத்திற்கிடமான செயல்பாட்டிற்குப் பிறகு CAPTCHA அல்லது proof-of-work சவால்களைச் செயல்படுத்தவும்.
- [ ] வழக்கத்திற்கு மாறான API பயன்பாட்டு முறைகளை (நேரம், அளவு, endpoints) கண்காணித்து எச்சரிக்கவும்.

### GraphQL சார்ந்த பாதுகாப்பு

- [ ] production சூழல்களில் introspection-ஐ முடக்கவும்.
- [ ] nested query தாக்குதல்களைத் தடுக்க query depth limiting செயல்படுத்தவும்.
- [ ] resource தீர்ந்துபோவதைத் தடுக்க query cost analysis பயன்படுத்தவும்.
- [ ] முடிந்தவரை production-ல் அனுமதிக்கப்பட்ட queries-ஐ மட்டும் whitelist செய்யவும்.

### Secrets மேலாண்மை

- [ ] வழக்கமான அட்டவணையில் API keys மற்றும் secrets-ஐ rotate செய்யவும்.
- [ ] signing செயல்பாடுகளுக்கு hardware security modules (HSM) பயன்படுத்தவும்.
- [ ] CI/CD pipelines-ல் secret scanning செயல்படுத்தவும்.
- [ ] secrets-ஐ version control-ல் ஒருபோதும் commit செய்ய வேண்டாம் - environment variables அல்லது secret managers பயன்படுத்தவும்.

### Zero Trust கட்டமைப்பு

- [ ] service-to-service தொடர்புக்கு mutual TLS (mTLS) செயல்படுத்தவும்.
- [ ] உள் சேவைகளிடமிருந்து வரும் அனைத்து கோரிக்கைகளையும் சரிபார்க்கவும்.
- [ ] தானியங்கி புதுப்பிப்புடன் குறுகிய கால tokens பயன்படுத்தவும்.
- [ ] முக்கியமான செயல்பாடுகளுக்கு request signing செயல்படுத்தவும்.

---

# பங்களிப்பு

இந்த repository-ஐ fork செய்து, சில மாற்றங்களைச் செய்து, pull requests சமர்ப்பிப்பதன் மூலம் பங்களிக்கலாம். ஏதேனும் கேள்விகளுக்கு `team@shieldfy.io` என்ற முகவரிக்கு எங்களுக்கு மின்னஞ்சல் அனுப்பவும்.
