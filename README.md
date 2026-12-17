# Moinot · masaüstü

Moinot'un Windows, macOS ve Linux uygulaması. Bu repoda kod yoktur; yalnız sürümler yayınlanır.
Uygulama kurulduktan sonra kendini otomatik günceller.

## macOS (Intel ve Apple Silicon, macOS 11+)

Terminal'i açın, şu satırı yapıştırın:

```bash
curl -fsSL https://github.com/emujdeci/moinot-desktop/releases/latest/download/install-mac.sh | bash
```

Son sürümü indirir, `/Applications`'a kurar ve açar. Sonraki güncellemeleri uygulama kendisi yapar.

<details>
<summary>DMG ile kurdum, "Moinot Açılmadı / Apple doğrulayamadı" diyor</summary>

Uygulama henüz Apple tarafından imzalanmadığı için tarayıcıdan indirilen DMG bu uyarıyı verir. Ya yukarıdaki satırı çalıştırın,
ya da **Sistem Ayarları → Gizlilik ve Güvenlik** → en altta "Moinot engellendi" → **Yine de Aç**. Ya da Terminal'de:

```bash
xattr -dr com.apple.quarantine /Applications/Moinot.app
```

DMG: [Moinot.dmg](https://github.com/emujdeci/moinot-desktop/releases/latest/download/Moinot.dmg)
</details>

## Windows 10/11

[Moinot-Setup.exe](https://github.com/emujdeci/moinot-desktop/releases/latest/download/Moinot-Setup.exe) — "Windows bilgisayarınızı korudu" çıkarsa **Ek bilgi → Yine de çalıştır**.

## Linux

[Moinot.AppImage](https://github.com/emujdeci/moinot-desktop/releases/latest/download/Moinot.AppImage) · [.deb](https://github.com/emujdeci/moinot-desktop/releases/latest/download/Moinot.deb) · [.rpm](https://github.com/emujdeci/moinot-desktop/releases/latest/download/Moinot.rpm)

Tüm sürümler: [Releases](https://github.com/emujdeci/moinot-desktop/releases)
