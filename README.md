# NovaShop – Final Projesi

## Projenin Amacı

Bu proje, e-ticaret müşteri hizmetlerinde kullanılan büyük dil modeli (LLM) tabanlı yapay zekâ ajanlarının güvenilirliğini artırmak amacıyla geliştirilmiştir.

Guardrails ve Human-in-the-Loop (insan onayı) mekanizmalarının ajan performansı, güvenliği ve işlem maliyeti üzerindeki etkileri deneysel olarak incelenmiştir.

## Karşılaştırılan Ajanlar

- **Baseline Agent:** Ek güvenlik katmanları bulunmayan temel LLM tabanlı ajan.
- **Guardrails Agent:** Girdi, çıktı, araç çağrısı kontrolleri ve insan onayı mekanizması içeren geliştirilmiş ajan.

## Kullanılan Teknolojiler

- Python
- Python IDLE
- Ollama
- Qwen3:1.7b
- OpenAI Python API kütüphanesi
- CSV tabanlı deney kayıtları

## Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| novashop_final.py | Prototipin kaynak kodu |
| results_final_baseline.csv | Baseline ajanının 20 deney kaydı |
| results_final_guardrails.csv | Guardrails ajanının 20 deney kaydı |

## Kurulum ve Çalıştırma

1. Python ve Ollama uygulamalarını yükleyin.
2. `pip install openai` komutunu çalıştırın.
3. `ollama pull qwen3:1.7b` komutuyla modeli yükleyin.
4. Ollama servisinin çalıştığından emin olun.
5. `novashop_final.py` dosyasını Python IDLE ile açın.
6. F5 tuşuna basarak prototipi çalıştırın.

## Deneysel Değerlendirme

Her iki ajan aynı 20 test senaryosu üzerinden değerlendirilmiş ve toplam 40 deney gerçekleştirilmiştir.

Deney kayıtlarında ajan yanıtları, araç çağrıları, güvenlik kontrolleri, adım sayıları, token kullanımı ve işlem süreleri bulunmaktadır.

## Güvenlik ve Etik

NovaShop, akademik amaçlarla geliştirilmiş bir simülasyondur. Gerçek müşteri verisi kullanılmamaktadır. İade, iptal ve diğer hassas işlemler gerçek sistemlerde gerçekleştirilmemektedir.

## Geliştirici

Zeynep Nisa Bahtiyar

İstinye Üniversitesi – Yönetim Bilişim Sistemleri

2026
