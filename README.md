# PrivacyLens AI

**Yapay Zekâ Destekli Görsel Mahremiyet Koruma Sistemi | AI-powered Visual Privacy Protection**

[Türkçe](#türkçe) · [English](#english) · [Teknolojiler / Tech stack](#teknolojiler--tech-stack)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-2563EB?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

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
