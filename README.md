# MyMap - Pixel Planet Map Data

Bu repository, Pixel Planet oyunu için harita verilerini içerir.

## İçerik

- **ocean-tiles/**: Okyanus ve kıta tile'ları
- **osm-tiles/**: OpenStreetMap tile'ları (referans amaçlı)
- **country-locations/**: Ülke kodları ve koordinatları
- **sphere-projection.blend**: 3D küre modeli (Blender)
- Diğer harita oluşturma ve dönüştürme araçları

## Kullanım

Detaylı kullanım talimatları için `utils/README.md` dosyasına bakın.

## VDS'e Kopyalama

VDS'e kopyalamak için:

```bash
scp -r utils/ocean-tiles root@94.154.34.121:/path/to/destination
```

veya SSH ile bağlanıp:

```bash
git clone https://github.com/imabrek/mymap.git
```

