# Praktikum Tailwind CSS PPWL_A 2026

## Praktikum 2: Perbedaan Tailwind v3 dan v4

### Dua Perbedaan Utama:

1. **Sistem Konfigurasi**
   - **v3**: Menggunakan file `tailwind.config.js` (JavaScript)
   - **v4**: Menggunakan `@theme` directive di CSS (CSS-based configuration)

2. **Performa dan Setup**
   - **v3**: Lebih berat, memerlukan setup PostCSS yang kompleks
   - **v4**: Lebih cepat dan ringan, setup lebih simpel dan langsung

### Kesimpulan:
Tailwind v4 lebih modern dengan pendekatan CSS-first yang membuat development lebih cepat dan file lebih ringan.

## Praktikum 4: Box Model dan Background Color

**Pertanyaan**: Komponen box model apa yang terpengaruh saat menggunakan `bg-blue-600`?

**Jawaban**: 
**Content dan Padding** adalah yang terpengaruh oleh `bg-blue-600`.

**Penjelasan**:
- Background color mewarnai area **Content** (isi elemen)
- Background color juga mewarnai area **Padding** (jarak dalam elemen)
- Margin dan Border tidak terpengaruh oleh background color, karena:
  - Margin adalah jarak di luar elemen
  - Border bisa punya warna sendiri dengan `border-[color]`

  ## Praktikum 7: Dark mode
  Link Screenshot Dark Mode: https://drive.google.com/file/d/1Er8185ZOilLIJukOIMmh1WdNImXOO88b/view?usp=drive_link