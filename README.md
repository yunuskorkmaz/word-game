# Kelime Oyunu

Bilgisayara karşı sesli oynanan, son harften kelime türetme oyunu.

**Canlı demo:** https://yunuskorkmaz.github.io/word-game/

## Özellikler

- Son kelimenin son harfiyle başlayan, söylenmemiş bir kelime söylenir
- Süre 8 saniye
- Türkçe konuşma tanıma ve seslendirme
- Skor tablosu

## Teknolojiler

React 17, TypeScript, Web Speech API, Create React App.

## Kurulum ve çalıştırma

`webkitSpeechRecognition` destekleyen bir tarayıcı (Chrome, Edge) ve mikrofon izni gerekir.

```sh
yarn
HTTPS=true yarn start   # mikrofon izni yalnız https üzerinde istenir
```

react-scripts 4 kullanır; Node 17 ve üzerinde `NODE_OPTIONS=--openssl-legacy-provider` gerekir.

## Test

```sh
yarn test
```

## Ekran görüntüsü

<!-- ![Ekran görüntüsü](docs/screenshot.png) -->
_Eklenecek._

## Durum ve lisans

Eski kişisel proje. Lisans dosyası yok.
