# PrivacyLens AI

**Yapay Zekâ Destekli Görsel Mahremiyet Koruma Sistemi | AI-powered Visual Privacy Protection**

[Türkçe](#türkçe) · [English](#english) · [Teknolojiler / Tech stack](#teknolojiler--tech-stack)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-2563EB?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

## Görsel analiz ve maskeleme / Visual analysis and redaction

```mermaid
flowchart TD
    A["Image / Görsel"]:::input --> B["Local image preprocessing / Yerel ön işleme"]:::process
    B --> C["OpenCV: QR detection"]:::process
    B --> D["EasyOCR: text + rules"]:::process
    B --> E["YOLO: plates and labels"]:::process
    C & D & E --> F["Sensitive regions / Hassas bölgeler"]:::process
    F --> G["Risk profile + human review"]:::store
    G --> H["Mask · Pixelate · Blur"]:::process
    H --> I["Redacted image + metadata cleanup"]:::result

    classDef input fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e,stroke-width:1.5px
    classDef process fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e,stroke-width:1.5px
    classDef result fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:1.5px
    classDef store fill:#fef3c7,stroke:#b45309,color:#78350f,stroke-width:1.5px
```

Görselin tamamı yerelde işlenir; hassas bölgeler kullanıcının kontrolüne sunulur. / The image is processed locally, and sensitive regions are presented for user review.

| Detected information / Tespit | Method / Yöntem | Suggested handling / Gizleme |
| --- | --- | --- |
| E-mail, phone, address | EasyOCR + text rules | Opaque mask |
| License plate, shipping label | YOLO | Region mask |
| QR code | OpenCV | Region mask |

**Temsili maskeleme / Illustrative redaction**

| Before / Önce | After / Sonra |
| --- | --- |
| example@example.com | █████████████ |
| Sample QR region | █████████████ |

*Bu tablo örnek maskeleme mantığını anlatır; uygulama ekran görüntüsü değildir. / This table illustrates masking; it is not an application screenshot.*

## Türkçe

Fotoğraf veya ekran görüntüsü paylaşırken telefon numarası, e-posta adresi, plaka ya da kargo etiketi gibi bilgiler istemeden görünür kalabiliyor. PrivacyLens AI'yi bu tür bilgileri paylaşım öncesinde tespit edip görsel üzerindeki hassas bölgelerin gizlenmesini kolaylaştırmak için geliştirdim.

Sistem, görüntü işleme ve metin tanıma yöntemlerini birleştirir. Görüntüler üçüncü taraf yapay zekâ servislerine gönderilmeden yerel olarak analiz edilir.

### Prototip özellikleri

- OpenCV ile görüntü ön işleme ve QR kodu tespiti.
- EasyOCR ve metin kurallarıyla telefon, e-posta ve adres bilgilerinin tespiti.
- Özel YOLO modeli ile plaka ve kargo etiketi analizi.
- Hassas bölgelerin işaretlenmesi ve açıklanabilir mahremiyet risk profili.
- Opak maske, pikselleştirme, bulanıklaştırma ve manuel sansürleme seçenekleri.
- Görüntü çıktısında EXIF/GPS metadata temizliği.

### Sınırlar

YOLO deneyleri sentetik veriye dayanır; gerçek dünya görüntülerindeki performans sınırlıdır. Kimlik kartı, banka belgesi, ekran ve yansıma tespiti mevcut sürümde uygulanmamıştır. Risk profili hukuki uyumluluk değerlendirmesi değildir. Düşük güvenli tespitler insan kontrolü gerektirebilir.

**Depo durumu:** Bu depo şu an proje tanıtımını içeriyor. Kaynak kodu ve çalıştırma talimatları henüz yayımlanmadı.

## English

PrivacyLens AI is a visual privacy prototype designed to help users detect sensitive information before sharing images online. It combines computer vision, OCR and explainable text rules to identify potentially exposed information and redact sensitive image regions locally, without sending images to third-party AI services.

### Prototype features

- Image preprocessing and QR code detection using OpenCV.
- Phone number, email and address detection using EasyOCR and text rules.
- Custom YOLO model for license plate and shipping label detection.
- Explainable privacy risk profiles and highlighted sensitive regions.
- Opaque masks, pixelation, blurring and manual redaction tools.
- EXIF/GPS metadata removal from image outputs.

### Limitations

YOLO experiments rely on synthetic data and real-world performance is limited. Identity documents, bank documents, screens and reflections are not supported by the current prototype. The risk profile is not a legal compliance assessment; low-confidence detections may need human review.

**Repository status:** This repository currently contains the project description. Source code and setup instructions have not been published yet.

## Teknolojiler / Tech stack

| Component / Bileşen | Technology |
| --- | --- |
| Computer vision | OpenCV, YOLO, Pillow |
| Text recognition | EasyOCR, rule-based text analysis |
| Backend | Python, FastAPI |
| Interface | React, TypeScript |

---
Developed by [Buse Nur Sarıkaya](https://github.com/busesrkya).
