# AI Bench

Сравнение 8 моделей генерации изображений с одинаковым промптом.

**Промпт:** японский сад, сакура, пруд, лодка, девушка в кимано, закат, дымка.

## Модели

| # | Модель | Провайдер | Промпт | Качество | Цена |
|---|---|---|---|---|---|
| 🥇 | Nano Banana 2 (Google) | Replicate | 9/10 | 9/10 | ~$0.067 |
| 🥈 | Flux 2 Pro (BFL) | Replicate | 8.5/10 | 9/10 | ~$0.055 |
| 🥉 | Flux Dev (BFL) | Replicate | 8/10 | 8.5/10 | ~$0.03 |
| 4 | GPT Image 2 (OpenAI) | Replicate | 8/10 | 8/10 | $0.01–0.41 |
| 5 | Flux Schnell (BFL) | Replicate | 7/10 | 7/10 | ~$0.003 |
| 6 | HF FLUX.1-schnell | Hugging Face | 6/10 | 6/10 | ~$0.003 |
| 7 | Pollinations.ai | — | 5/10 | 4/10 | Бесплатно |
| 8 | Ideogram v3 | Replicate | 5/10 | 7/10 | ~$0.03 |

## Вывод

- **Точность промпта** — Nano Banana 2 (Google Gemini 3.1 Flash Image)
- **Качество** — GPT Image 2 (High) или Flux 2 Pro
- **Цена/качество** — Flux Dev ($0.025–0.03)
- **Черновики** — Flux Schnell ($0.003) или Pollinations.ai (бесплатно)

## Деплой

Проект настроен для Netlify — `netlify.toml` внутри.

[![Netlify Status](https://api.netlify.com/api/v1/badges/placeholder/deploy-badge.svg)](https://app.netlify.com)
