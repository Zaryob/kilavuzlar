---
translation_key: guide-docker-README
lang: tr
title: "Docker"
scope: "Docker kılavuzları: Buildx ile çok mimarili imajlar, scratch ile statik C++, GUI uygulamaları, multi-stage C++ derlemesi ve USB aygıt erişimi."
permalink: /docker/
nav_order: 2
redirect_from:
  - /docker/README.html
---

# Docker

Konteynerde derleme, GUI ya da USB aygıtıyla uğraşıyorsan buradan başla.
{: .guide-when}

Linux konteynerleri için derleme, donanım entegrasyonu ve imaj hazırlama notları.

1. [Çok mimarili imaj oluşturma](coklu-mimari-imajlar.md): Buildx ile AMD64 ve ARM64 için derleme.
2. [scratch ile statik uygulama](scratch-ile-statik-uygulama.md): C++ uygulamasını derleyip boş taban imajda çalıştırma.
3. [GUI uygulaması çalıştırmak](gui-uygulamasi-calistirmak.md): X11, Wayland, display socket, GPU hızlandırma ve yetkilendirme.
4. [C++ uygulaması derleyip test etmek](cpp-derleme-ve-test.md): Multi-stage build, CMake, CTest ve dependency caching.
5. [USB aygıt erişimi neden başarısız olur?](usb-aygit-erisimi.md): Aygıt eşleme, çekirdek modülleri ve host kısıtlamaları.
