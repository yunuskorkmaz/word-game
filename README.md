# Kelime Oyunu

Bilgisayara karşı sesli oynanan kelime oyunu: son söylenen kelimenin son harfiyle başlayan, daha önce söylenmemiş yeni bir kelime söylenir. Süre 8 saniyedir.

Demo: https://yunuskorkmaz.github.io/word-game/

Konuşma tanıma `webkitSpeechRecognition` ile yapılır; Chrome ve Edge gibi tarayıcılar ve mikrofon izni gerekir.

## Kurulum

```sh
yarn
HTTPS=true yarn start   # mikrofon izni yalnız https üzerinde istenir
yarn test
```

react-scripts 4 kullanır; Node 17 ve üzerinde `NODE_OPTIONS=--openssl-legacy-provider` gerekir.

## Ekran görüntüsü

<!-- docs/screenshot.png ya da GIF ekleyin: ![Ekran görüntüsü](docs/screenshot.png) -->
_Eklenecek._

## Teknolojiler

React 17, TypeScript, Web Speech API, Create React App.

## Lisans

Bu repoda lisans dosyası yok.
